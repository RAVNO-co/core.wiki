This document describes the domain model implemented in `src/core/domain`. 

All objects represents one bounded context: **receipt splitting**. This bounded
context contains the concepts and rules needed to record a shared receipt,
assign consumption and payment responsibility, and calculate who owes money to
whom. 

# Model definitions
**Relations scheme**
```mermaid
classDiagram
    direction LR

    class Receipt {
        <<Aggregate root>>
        ReceiptID id
        ReceiptTitle title
        UserID author_id
        datetime created_at
        Set~UserID~ participant_ids
        Map~LineItemID, LineItem~ _items
        bool is_filled
        append_participant(UserID)
        remove_participant(UserID)
        append_item(LineItem)
        remove_item(LineItemID, Amount)
        assign_consumption(LineItemID, UserID, Amount)
        assign_payment(LineItemID, UserID, Amount)
        unassign_consumption(LineItemID, UserID, Amount)
        unassign_payment(LineItemID, UserID, Amount)
    }

    class LineItem {
        <<Domain model>>
        LineItemID id
        LineItemName name
        Amount total_amount
        Money price
        Assignment consumptions
        Assignment payments
        Amount free_amount
        bool is_filled
        add_consumption(UserID, Amount)
        add_payment(UserID, Amount)
        remove_consumption(UserID, Amount)
        remove_payment(UserID, Amount)
        reduce_amount(Amount)
        can_merge(LineItem)
    }

    class Assignment {
        <<Internal object>>
        AssignmentKind kind
        Map~UserID, Amount~ values
        Amount total
        assign(UserID, Amount, Amount limit)
        remove(UserID, Amount)
    }

    class User {
        <<Domain union model>>
        UserID id
        UserNickname nickname
    }

    class DummyUser {
        <<User variant>>
    }
    class RealUser {
        <<User variant>>
    }

    class Amount {
        <<Value object>>
        positive Decimal value
    }
    class Money {
        <<Value object>>
        positive Decimal value
    }
    class AssignmentKind {
        <<Enum>>
        CONSUMER
        PAYER
    }
    class ExternalID {
        <<Value object>>
        ExternalUserID id
        IntegrationProvider provider
    }

    class Settlement {
        <<Value object>>
        tuple~SettlementItem~ items
        Money total
    }
    class SettlementItem {
        <<Value object>>
        LineItemID line_item_id
        LineItemName name
        Amount amount
        Money price
    }
    class PaymentTable {
        <<Value object / view>>
        Map~UserID or None, Settlement~
    }
    class ConsumptionTable {
        <<Value object / view>>
        Map~UserID or None, Settlement~
    }
    class TransactionInstructions {
        <<Value object / view>>
        Map~DebtorID, Map~PayerID, Money~ reasoning
    }

    Receipt "1" *-- "0..*" LineItem : owns / indexes by LineItemID
    Receipt "1" o-- "1..*" User : references participants by UserID
    Receipt "1" --> "1" User : author_id reference
    LineItem "1" *-- "1" Assignment : consumptions
    LineItem "1" *-- "1" Assignment : payments
    Assignment "0..*" --> "1" User : assigns UserID
    Assignment --> AssignmentKind : has kind
    LineItem --> Amount : total/free amounts
    LineItem --> Money : unit price
    Receipt --> ReceiptID : identity
    LineItem --> LineItemID : identity
    User --> UserID : identity
    Settlement "1" *-- "0..*" SettlementItem : contains
    SettlementItem --> LineItemID : source reference
    SettlementItem --> Amount : assigned amount
    SettlementItem --> Money : unit price
    PaymentTable ..> Settlement : groups payer settlements
    ConsumptionTable ..> Settlement : groups consumer settlements
    TransactionInstructions ..> PaymentTable : derived from
    TransactionInstructions ..> ConsumptionTable : derived from
    DummyUser --|> User
    RealUser --|> User
    User ..> ExternalID : may be integrated externally
```

## `Receipt`
**Aggregate root**.
The consistency boundary for shared purchases. It owns the participant list and line items, and provides operations that can change the aggregate.
Its `ReceiptID` provides identity across the aggregate's lifetime.

A receipt contains zero or more line items and its author in `participant_ids` when created by `CreateReceipt`.

`Receipt.append_item` merges new LineItem into existing one if they have same `name` and `price`; their amounts and assignments are combined.

Removing a participant removes that user's consumer and payer assignments from every line item in the aggregate.

## `LineItem`
**Domain model within the `Receipt` aggregate**.
A purchasable entry in a receipt, identified by `LineItemID`. It describes the item name, quantity (`Amount`), and unit price (`Money`), and owns the consumer and payer assignments.

Each line item has independent consumer and payer assignments. The same user can occur in either or both collections

## `Assignment`
**Internal object**.
A mutable collection of `UserID` to `Amount` mappings for either `CONSUMER` or `PAYER` responsibility type. it enforces non-negative values and prevents the assigned total from exceeding the line-item limit. It has no identity outside its `LineItem` and should be treated as a part of `LineItem`

## `Amount`
**Value object**
A positive decimal quantity representing how much of a line item is involved. It is used for physical or countable quantities, such as the number of portions or the quantity consumed. It has no identity and validates that finite values are greater than zero.

## `Money`
**Value object**
A positive decimal monetary value representing a price or payment amount. It is deliberately distinct from `Amount`, even though both are implemented as decimal wrappers, so the model does not confuse a quantity of an item with its currency value.

## `User`
**Domain union model**.
The domain-level participant concept. Both variants has the same domain identity and nickname shape. 
### `RealUser`
A user entity representing an actual application user.

Only `RealUser` can be receipt's author
### `DummyUser`
A virtual stand-in for a real person who cannot join the receipt yet. It allows the receipt to record that person's participation, consumption, or payment responsibility in advance. It has a stable `UserID` and a `UserNickname`. 

The dummy can later be replaced with a real user by an application-layer workflow

## `Settlement`
**Immutable value object**.
A reporting snapshot of line item amounts assigned for one user. It's `total` is calculated from item price and amount. It's items copy the line-item ID, name, amount, and price without taking ownership of the line items.

## Assignment Tables
**Immutable value objects / view**
### `PaymentTable`
A mapping from payer `UserID` (or `None` for unassigned amounts) to `Settlement`. It is produced from the receipt's payer assignments
### `ConsumptionTable`
A mapping from consumer `UserID` (or `None` for unassigned amounts) to `Settlement`. It is produced from the receipt's consumer assignments 

## `TransactionInstructions`
**Immutable value objects / view**
A debtor-to-payer mapping of `Money` transfers. It is calculated by matching `ConsumptionTable` against `PaymentTable` after the receipt is fully filled

# Services and object transformations scheme
```mermaid
flowchart LR
    CreateRealUser[CreateRealUser] --> RealUser[(RealUser)]
    CreateDummyUser[CreateDummyUser] --> DummyUser[(DummyUser)]
    CreateLineItem[CreateLineItem] --> LineItem[(LineItem)]
    CreateReceipt[CreateReceipt] --> Receipt[(Receipt aggregate)]
    RealUser -. author .-> CreateReceipt
    LineItem -->|append_item| Receipt
    RealUser -. participant UserID .-> Receipt
    DummyUser -. participant UserID .-> Receipt

    Receipt --> FormConsumptionTable[FormConsumptionTable]
    Receipt --> FormPaymentTable[FormPaymentTable]
    FormConsumptionTable --> ConsumptionTable[(ConsumptionTable)]
    FormPaymentTable --> PaymentTable[(PaymentTable)]
    ConsumptionTable --> FormTransactionInstructions[FormTransactionInstructions]
    PaymentTable --> FormTransactionInstructions
    Receipt -->|must be fully filled| FormTransactionInstructions
    FormTransactionInstructions --> Instructions[(TransactionInstructions)]
```

# Domain errors
## Invariants and domain errors

- `Amount` and `Money` reject finite values less than or equal to zero.
- An assignment cannot exceed the line item's total amount
  (`OverAssignmentError`) and cannot be reduced below zero
  (`NegativeAssignmentError`).
- A participant must be present before being assigned to an item
  (`UserNotParticipantError`).
- An item operation must target an item owned by the receipt
  (`LineItemNotInReceiptError`).
- An item cannot be reduced by more than its free amount when existing
  assignments would be invalidated (`AmountInUseError`).
- Only line items with matching name and price can be merged
  (`LineItemNotCompatibleError` otherwise).
- Transaction instructions require every line item to be filled
  (`ReceiptNotFullyFilledError`).