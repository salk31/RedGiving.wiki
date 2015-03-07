[SUDEP Action](https://www.sudep.org/) aims to prevent epilepsy deaths. The majority of its income comes from families who have lost someone to epilepsy. For this reason, it is important for them to keep track of how much money has been raised in memory of someone who has died. To support this in the database, each deceased person is designated as an “Account” (salesforce language is clumsy here). This account contains all contacts which are relevant to that deceased person and the relationship between them. It also links to relevant fundraising pages from online platforms such as just giving and much loved. These are designated as a sub-account to the deceased person to allow the charity to see the nature of each fundraising activity in relation to the person who has died. This enables SUDEP Action to provide a much more personal service to fundraisers, paying particular attention to those who have been personally bereaved and may need additional emotional support.

**RedGiving** (free) to import VirginMoney, JustGiving and MuchLoved donations.

**RollupHelper** (free) to provide sub totals for the "top" Account and each sub Account that relates to a particular fundraising page (created by RedGiving).

Fields and forumla:
* Raised - Standard Rollup of Opportunity totals
* Raised_By_Children - Rollup Helper of sub Account Raised
* Raised_Total - Standard Formula of Raised_By_Children + Raised

**DupeCatcher** (free) catches duplicates created via normal UI, RedGiving or any other source.
As of Nov 2014 just testing with matching via Contact email address.

**MailChimp** (free integration but paid MailChimp account) sending mail shots.
* Create a single list in MailChimp with a very generic name e.g. "Salesforce Contacts"
* In SF create a MC Query to return all your Contacts (not query criteria)
* Don't bother with MC Query and segments - the criteria are not documented, you can't remove contacts from a segment and you can't clone a query to fix/test.
* Use the SF report tool to generate a list of emails for the segment and copy/paste them into a static segment in MC.

