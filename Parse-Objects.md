
## Transaction:
### .amount (number) :
The value of the Transaction in cents when the Transaction is for a user paying a business or a business donating money to a charity.
### .currency_code (string) :
The currency code e.g. EUR. For Sharepoint only Transactions the string SP should be used.
### .sharepoints (number) : 
The amount of sharepoints for this Transaction. If this is a real money Transaction this value the result of amount * sharepointsPerEuro. If this is a donation of sharepoints to a charity this value will be the number of sharepoints donated.
### .transactionType (number) :
An enum to represent the type of Transaction, where 0 = undefined (this is an error), 1 = Purchase, 2 = Donation
### .status (number) : 
An enum to represent the current status of the Transaction in the approval process. Where 0 = undefined (this is an error), 1 = approved, 2 = pending, 3 = rejected.
### .sender_name (string) : 
The name of the entity sending the money/sharepoints. This may can be aUser.username or aBusiness.businessName. Used to display the name of the sender in the transaction history on iOS & Android.
### .recipient_name (string) : 
The name of the entity recieving the money/sharepoints. This may can be aBusiness.businessName or aCharity.businessName. Used to display the name of the recipient in the transaction history on iOS & Android.
### .business (pointer) : 
A pointer to the Business object that is the recipient in a purchase Transaction.
### .customer (pointer) : 
A pointer to the User object that is the sender in a purchase Transaction.
### .charity (pointer) : 
A pointer to the Charity object that is the recipient in a donation Transaction.
### .clientDonator (pointer) : 
A pointer to the User object that is the sender in a donation Transaction.
### .businessDonator (pointer) : 
A pointer to the Business object that is the sender in a donation Transaction.