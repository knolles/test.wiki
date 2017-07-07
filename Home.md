Welcome to the test wiki!

Objective:
Organization invest in sophisticated information or data leakage prevention solutions. However, we had almost 20.000 standing privileges with our organization. Most of them were “developer access” privileges, meaning local admin rights. Others included USB write blocks, web file upload blocks, social media and other website filters for example. Analysis revealed that most privileges weren’t even necessary for the users’ job tasks. They had just been requested for convenience reasons or they were simply piled up over time while working in different departments. Business need justification provided were often unclear of existing at all.
The problem we faced: How could we ensure privileges did not open up holes in our data leakage prevention? And how could it be that so many privileges should be necessary for our business to run. It seemed like there were a lot of privileges that weren’t actually needed. How can we prevent data leakage through the misuse of privileges? (Das hier muss das Ende bleiben wegen Überleitung?)


Also mention regulatory requirements to secure data?

Granting exceptions to technical information leakage controls based on business need is fine, but may ignore
the inherent information leakage risk. In large organization, the number of exceptions might reach a point
where transparency on how this effects the organization’s information leakage risk is lost. Many exceptions
might actually pose a risk for the organizations, as they might allow users to transfer sensitive information
outside of the organizations’ control.

Es muss noch klar herauskommen was information/data leakage und data loss is. Confidential or sensitive information that is disclosed.
Why should we care?
Hier steht noch “data loss”!!!
While information security sometimes tend to focus on malicious attackers or outsiders, the insider threat cannot be ignored. The insider threat in this case does not only include malicious actors, who are for example trying to leak data for financial gain. Unintentional information and data leakage must also be taken into account. Hier noch die Studies einfügen! 
KEINE NOTES NEHMEN!



How can we achieve that?
The basic idea is very simple. If someone has access to sensitive or confidential information, he should not have privileges. Privileges like USB write access or web file upload would enable him to not only access the data, but move the data outside of the organizations control through the means of his privileges. Although we are not looking at access management (e.g. user access right to applications or business functions) here, a similar principle like segregation of duties applies. Access to sensitive information and privileges should not be combined!
In order to do this, we need to rethink privilege management. At least in our organization, privileges were requested and approved via a workflow tool, in which the requestor only had to enter a business reason or need. The approver would grant the privilege based on the business need. The workflow or process does not factor in the access to confidential information of the requestor. The idea is to present the approver with exactly that information. The approver is then able to make a decision to not grant the privilege because of the inherent data leakage risk.
With limiting privileges and thereby the ability for employees to move data out of the organization, organizations can proactively prevent data leakage incidents from happening, or at least minimize the chance.
This presentation will outline our approach how we extended our privilege management to minimize and eliminate data leakage channels.
KEINE NOTES NEHMEN!



Background story
In our organizations we faced an enormous number of almost 20.000 privileges. Privilege have gotten out of control. Investigations revealed that many privileges were not essentially needed for the respective holders to do their job tasks. Many were accumulated over time, many were simply requested for convenience purposes like installing a custom internet browser.
In our case the goal was to first remove the privileges that posed a data leakage risk, meaning the holder had access to sensitive information and therefore would be able to move it out of the control of the organization. And second, we wanted to establish a more profound privilege management workflow and approval process to limit the number of privileges in the future.
KEINE NOTES NEHMEN!



Identify restricted users
To be able to revoke the privileges that open up possible data leakage channels, we need to identify those employees who have access to confidential information. In this example, we assume that leaking “internal” classified information is acceptable in regard to damage to the organization. To identify access to information we take a look at the application a user has access to and the information processed in that application. If a user has access to an application that processes “confidential” information, the user will be restricted in having privileges. In this context, we categorize the user as “RESTRICTED”, meaning he should not be granted privileges.


Limit RESTRICTED user
Add “RESTRICTED” under Bob in slide!
In our example, if a user is categorized as RESTRICTED, he is not allowed to get a USB write privilege. The privilege would enable him to leak the confidential information he has access to. Any user not categorized as RESTRICTED would be allowed to have the privilege. Nonetheless, the user still needs to have a valid business need for the privilege to be approved.


Expand user categorization
Reality is usually more complex. We have different information classes (e.g. confidential, highly confidential) and a variety of means to access that information. Therefore, there would be more than one user category. For example, three user categories like “low RESTRICED”, “medium RESTRICTED” and “highly RESTRICTED” are possible. In this case users categorized as “highly RESTRICTED” would be allowed the least amount of privileges. Where “low RESTRICTED” users may be allowed some privileges, but not all.
Some possible criteria for user categorization include access to file shares (depending on the classification of the data on the file share) and access to applications (ass seen before). Also, the business unit or role might be an indicator for access to sensitive information. For example, an employee in high volume stock trading should not be able to have access to data leakage channels. Information leaked could result in serious regulatory punishment if exploited. In our case even the country was used as an indicator. Users living and working in specific countries were assumed to have a higher risk of leaking data.
KEINE NOTES NEHMEN!


Expand privileges in scope
While we have different categories for users, we also have a number of privileges that we want to control. In the example seen in the slide, a user is permitted a specific set of privileged based on his categorization. A low RESTRICTED user is not allowed to have local admin rights and USB write access. A medium RESTRICTED user is also not allowed the web file upload privilege. In this diagram we can also see that “higher restricted” categories inherit privilege limitation. In other words, a highly RESTRICTED user should never be allowed a privilege that a low RESTRICTED user is not allowed.
Real world application
In certain situation exceptions to information leakage control might still be necessary despite the possibility of information leakage.
In our case we introduced a special purpose encrypted USB storage devices that users in need would be able to use for data transfer. The user would not be allowed any USB write access, but only be able to write to these provided USB storage devices. Additionally, the access would only be granted for a very short timeframe, normally just one business day.
Other special circumstances include for example the need to be able to connect special equipment like label printer. Marketing units needing access to social media site, including web upload privileges, to be able to represent the organization on the respective sites. Also, in heavily regulated industries it is often necessary for certain business units to be able to transfer data to and from USB mass storage devices in order to exchange information with authorities. In our case one authority (not further specified) required the data to be provided on a floppy disk. In such cases, a USB write access exception to be able to use such devices might be necessary to conduct business.
The crucial element in all cases is the implementation of monitoring and logging capabilities. Active monitoring and logging enables organizations to know where and when sensitive data is transferred. Other technical solutions include putting users in such cases on segregated network segments, on which no confidential information resides. Especially in the case of software developers, it is very common for organizations to set up a dedicated development environment separate from the internal network. Moreover, to follow best practices, the internal network should even be segregated according to the different categories of information that organizations own.
Nonetheless, we were able to reduce the number of privileges dramatically to below five thousand.


Implementation challenges
UPDATE: Information access correlation
In our project we faced several implementation challenges. The first one being to establish a database to correlate all the information we needed to be able to determine which user has access to what classified information. Data was spread over several different applications and databases within the bank, all with different formatting standards. The challenge was to standardize the data to be able to run analysis. The output of the analysis was the user categorization.
Afterwards, we enhanced the approval workflow to accommodate the additional information for requesters and approvers. We also added additional approval steps in case conflicts were identified in a request.
Also, we needed to make sure known conflicts (conflicts or privileges that were approved regardless of what should be allowed) were specially addressed with monitoring & logging. If we cannot prevent a data leakage channel, at least we wanted to make sure we would be able to identify the channel data was leaked through afterwards.
KEINE NOTES NEHMEN!


Requirements for implementation
Also keep in mind that for any of this to work, we need




