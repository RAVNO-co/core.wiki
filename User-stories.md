Glossary is partially given in [[Domain‐driven design model](https://github.com/RAVNO-co/core/wiki/User-stories/Domain%E2%80%90driven-design-model)](Domain‐driven-design-model)
This document describes application layer invariants, with described agent behavior as exception.  All domain checks is described in [[Domain‐driven design model](https://github.com/RAVNO-co/core/wiki/User-stories/Domain%E2%80%90driven-design-model)](Domain‐driven-design-model), `application tries to` wording refers to domain checks.
# Roles
**User** - A person who uses the application.

**Receipt Author** - The person who creates a receipt and can invite others to join it.

**Invitee** - A person who has been invited to join a receipt but has not yet joined.

**Participant** -  application user. A person included in a receipt who may be assigned a share of an item's consumption, responsibility for paying for an item, or both.  He also manages assignees.

**Payer** -  A person responsible for their share of the items payed.

**Consumer** - A person responsible for their share of the items consumed.

**Debtor** - A person who owes money to another participant after the receipt is settled.

**Creditor** - A person who is owed money by another participant after the receipt is settled.
# Stories
## User access
```gherkin
Feature: User access
  As a user
  I want to enter thru third-party identity provider
  So that I can use the app without creating separate password

  Scenario: First-time user opens the app
    Given user has not registered in the application
	And has a valid identity with the third-party provider
    When user opens the app
    Then prompt user to choose a nickname
	When user enters nickname
	Then create user's account
    And display them receipt list

  Scenario: Returning user opens the app
    Given user already has application account
    When user opens mini app
    Then authenticate user as the existing account
    And display them receipt list
```

## Receipt creation
```gherkin
Feature: Receipt creation
  As an receipt author
  I want to create receipt
  So that i can record puchases and divide costs

  Scenario: Create a receipt
	Given author is authenticated
    When author creates a new receipt
	Then prompt author to choose title
    When author enters eceipt's title
    Then Create a new receipt
	And display receipt chat
```

## Invitation sharing
```gherkin
Feature: Invitation link sending
  As a receipt author
  I want to invite other people
  So that they can participate in recording and splitting the purchase

  Scenario: Share an invitation
    Given receipt is created
    When author choses to invite other person
	Then generate an invitation link
    And display "share" dialogue
```

## Receipt joining
```gherkin
Feature: Receipt joining
  As an invitee
  I want to join receipt
  So that i can view and contribute to the shared purchase

  Scenario: New user opens an invitation
    Given invitee opened valid invitation link
      And invitee does not have an application account
    When invitee completes sign-up
    Then display receipt chat
    And prompt invitee join option

  Scenario: Existing user opens an invitation
    Given invitee opened valid invitation link
      And invitee has an application account
        When application authenticates user
        Then display receipt chat
        And prompt invitee join option

  Scenario: Join as a new participant
	Given invitee opened valid invitation link
	And invitee is authenticated
	When invitee chooses to join as new user
	Then add invitee to the participants list
  
  Scenario: Replace a dummy user 
	Given invitee opened valid invitation link
	And invitee is authenticated
	When invitee chooses to replace the dummy participant
	Then add invitee to the participants list
	And give invitee dummy participants shares
	And delete dummy participant

  Scenario: Participant opens invite link
    Given invitee opened valid invitation link
    And invitee is already participant
    Then display receipt chat

```
## Receipts list
```gherkin
Feature: Receipts list
  As a participant
  I want to see all receipts in wich i participates
  So that I could return to them later

  Scenario: List receipts
	Given user is authenticated
	And user participates in at least one receipt
	When user opens the app
	Then list their receipts

  Scenario: No receipts exists
	Given user is authenticated
	And user does not participate in any receipt
	When user opens the app
	Then offer to create a receipt
```
## Receipt details
```gherkin
Feature: View receipt details
  As a participant
  I want to see structured payment and consumption details
  So that I can understand receipt state

  Scenario: View receipt detais
	Given user is participant in a receipt
	And receipt contains line items
	When participant opens receipt details
	Then show line item information

  Scenario: No line items added
	Given user is participant in a receipt
	And receipt does not contain line items
	When participant opens receipt details
	Then offer to add line items
```
## Receipt management
### Extract line items
```gherkin
Feature: Extract line items from messages
  As a participant
  I want to send message with puchase information
  So that agent can identify and structure line items

  Scenario: Message contains clearly identified line item
    Given message contains all line items atributes
	When participant sends the message
	Then agent proposes line item
	And application tries to add the line item to the receipt
	And line item is unassigned

  Scenario: Message contains incomplete item information
    Given message does not contain enough information
	When participant sends the message
	Then agent asks for the missing information

  Scenario: Message may refer to existing line item
    Given message contains similar line item
    And agent cant decide action by line item's amount
	When participant sends the message
	Then agent asks for the clarification
```
### Manage participants
```gherkin
Feature: Manage participants from messages
  As a participant
  I want to describe people in messages
  So that agent can identify them and manage dummy participants if needed

  Scenario: Message identifies a new person
    Given message identitied not participant person
	When participant sends the message
	Then agent proposes dummy user
	And application tries to add dummy user to the receipt

  Scenario: Message refers ambiguously to a person
    Given receipt contains multiple participants who could match
	When participant sends the message
	Then agent asks for the clarification
```
### Assign payments and consumptions
```gherkin
Feature: Assign payments and consumptions
  As a participant
  I want to describe line item assignments
  So that agent can assign payment and consumtions

  Scenario: Message clearly assigns an item to a participant
    Given receipt contains referenced line item
	And receipt contains the referenced participant
	And message identifies assignment kind and quantity
	When participant sends the message
	Then agent proposes the payment or consumption assignment
	And application tries to add assignment

  Scenario: Message does not distinguish payment from consumption
    Given receipt contains referenced line item
	And receipt contains the referenced participant
	And message could describe either payment or consumption
	When participant sends the message
	Then agent asks for the clarification 
```
### Correct receipt data
```gherkin
Feature: Receipt management
  As a participant
  I want to describe errors
  So that aget can propose corrections

  Scenario: Remove an incorrect assignment
    Given line item has assignment
    When participant requests removal of that assignment
	Then agent proposes update
	And application tries to apply update

  Scenario: Remove line items quantity
    Given line item has line item
    When participant requests to remove line item
	Then agent proposes partitial or whole line item remove
	And application tries to apply update

  Scenario: Remove a dummy participant
    Given line item has dummy participant
    When participant requests to remove dummy participant
	Then agent proposes dummy user removal
	And application tries to apply update
	And dummy user's items become unassigned

  Scenario: Message contradicts existing receipt data
    Given the message conflicts with existing receipt data
    And the intended change cannot be determined confidently
	When participant sends the message
	Then agent explaint confliction information
	And agent asks for clarification
```
## Attach image to a message
```gherkin
Feature: Attach image to a message
  As a participant
  I want to append images to message
  So agent can extract puchase info without me typing it manually

  Scenario: Sending message with image
    Given participant is composing a message
    When participant attaches image to message
    Then upload message
	And show upload status
    When upload succeeds
	Then image is associated with the message
```
## Form transaction instructions
```gherkin
Feature: From transaction instructions
  As a participant
  I want to get transaction instructions
  So that I can return my debt

  Scenario: For insruction for fully fillid receipt
	Given Every line item is fully assigned
	When Participant requests transaction instructions
	Then display each transfer's debtor, creditor, amount ant transaction method

  Scenario: Receipt has unassigned line items
	Given At least one line item is not fully assigned
	When Participant requests transaction instructions
	Then display not assigned line items
```
## Extra: Rollback receipt changes
```gherkin
Feature:  Rollback receipt changes
  As a participant
  I want to undo receipt change
  So i can rewrite instruction from last corect state
```
## Extra: Record voice messages
```gherkin
Feature: Sending voice messages
  As a participant
  I want record voice message
  So I can provide info without typing it manually

  Scenario: Record voice message
    When participant records a voice message
	And participant finishes recording
    Then upload voice message
	And show upload status
    When upload succeeds
	Then voice is associated with the message
```