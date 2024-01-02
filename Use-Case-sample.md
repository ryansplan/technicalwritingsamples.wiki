**Use Case Name:** Transferring Money Online

**Use Case ID:** UC001

**Scope:** Online Banking System

**Level:** User Goal

**Primary Actor:** Bank Customer

**Stakeholders and Interests:**

**Bank Customer:** Wants to securely and efficiently transfer money to another account.

**Bank:** Wants to provide a secure, reliable, and user-friendly online service.

**Preconditions:**

1. The customer must have an online banking account.
1. The customer must be logged into the system.
1. The customer's account must have sufficient funds for the transfer.

**Postconditions:**

1. Money is debited from the customer's account.
1. Money is credited to the recipient's account.
1. Both parties receive confirmation of the transaction.

**Main Success Scenario (Basic Flow):**

1. The customer logs into their online banking account.
1. The customer selects the option to make a transfer.
1. The customer enters the recipient's account details and the amount to transfer.
1. The system verifies the details and the availability of funds.
1. The customer confirms the transfer.
1. The system processes the transfer.
1. The system displays a confirmation message to the customer.
1. The system sends a transaction receipt to the customer's email.

**Extensions (Alternative Flows):**

**Invalid recipient details:**
1. The system displays an error message.
1. The customer re-enters recipient details.

**Insufficient funds:**
1. The system notifies the customer about the insufficient balance.
1. The customer either cancels the transaction or transfers a smaller amount.

**Special Requirements:**

1. The system must comply with financial transaction security standards.
1. The transaction process should not take more than 2 minutes.

**Technology and Data Variations List:**

The customer can perform the transaction on different devices (e.g., computer, smartphone).

**Frequency of Occurrence:**

Could be a frequent task as customers often need to transfer money.

**Open Issues:**

1. How to handle international transfers.
1. Measures to prevent fraudulent transactions.
