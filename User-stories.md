## Glosary
**Receipt** - set of users plus set of line items to split

**Third party app** - Telegram and Max #TODO

## Roles
**Payer** is owed money

**Consumer** owes money

**Author** created receipt

**Participant** needs to join

**User** is any user

## Stories
### User singup
```gherkin
Feature: User singup
  As a user
  I want to enter thru third-party app
  So that I use app without giving phone number and remembering credentials

  Scenario: New user sings up
    Given user is new
    When user opens mini app
    Then ask their nickname with prefilled third-party nickname
    And show them receipt list

  Scenario: Registered user tries to sing up
    Given user already registered
    When user opens mini app
    Then log them in
    And show them receipt list
```

### Receipt creating
```gherkin
Feature: Receipt creating
  As a author
  I want to create receipt
  So that i can split bills

  Scenario: New receipts created
    When user clicks create new receipt
    Then ask receipt's title
    And create new receipt
```

### Invitation link sending
```gherkin
Feature: Invitation link sending
  As a author
  I want to invite participants
  So that other peple will be able to see and change bills

  Scenario: Invitation sharing
    Given author created receipt
    When author clicks invite participand
    Then open third-party window with invitation message forwarding
```

### Receipt joining
```gherkin
Feature: Receipt joining
  As a participan
  I want to join others receipts
  So that i will be able to see and change bills

  Scenario: New user follows invitation-link
    Given user is new
    When they follow link
    Then use sign up story
    And let choose to invite as dummy user or new user
    And add to receipt invited to

  Scenario: Existing user follows invitation-link
    Given user is already registered
    When they follow link
    Then log them in
    And let choose to invite as dummy user or new user
    And add to receipt invited to
```

