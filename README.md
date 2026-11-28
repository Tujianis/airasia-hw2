Use Case Tracibility:
Use Case | PHP Page(s) | Database Table | Test Evidence

Add Gift Card | card-add.php | GIFTCARD | submitted valid results and it appeared in card-list.php

View List | card-list.php | GIFTCARD | went to the page and all cards in the DB displayed

View Details | card-lists.php/card-details.php | GIFTCARD | selected a gift card to view and clicked on the 'view link' and it showed me the card data

Update Data | card-update.php/update-card.php | GIFTCARD | inputted valid inputs and the change was reflected on the card-list page

Delete Card | card-delete.php | GIFTCARD | Card no longer appears in card-lists once selected and confirmed for deletion.

Log in to System | login.php, authenticate.php | USER | users successfully log in with required accounts.

Log out of system | logout.php | session | user returns to login and cannot open protected pages.

Add new Customer | cust-add | USER, ACCOUNT | new customer created with hashed password.

View customer profile and points | customer-profile.php | USER, ACCOUNT | Customer only sees their own information

Redeem a Gift Card | redeem.php, process-redemption.php | ACCOUNT, GIFTCARD, REDEMPTION | successful redemption inserts record and reduces points.