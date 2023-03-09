# [SAPConnect](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-us/4a/25a64d08a81c67e10000000a42189c/frameset.htm)
SAPconnect offers a uniform interface for external communication that supports sending using telecommunication services such as fax, text messaging (pager/SMS), and e-mails.

SAPconnect provides a direct connection to the Internet through the SMTP plug-in of the SAP Web Application Server. This enables you to send and receive e-mails, faxes, and text messages (pager/SMS) directly, without having to use additional external communication systems. For more information, see [SMTP Configuration Guide](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-us/49/e5e6a986420896e10000000a421937/content.htm).














RSCONN01

![image](https://user-images.githubusercontent.com/12990241/223878336-a8798453-2678-4cbd-86c2-43f10a697f95.png)



Notes
----------------------
We used exits in mail sending functional module. We changed subject line and mail Id
your option also looks good . If you are in ECC, you can make use of implicit enhancements SX_OBJECTS_SEND
----------------------
Check the follwing thread [http://scn.sap.com/thread/1627557](https://answers.sap.com/thread/1627557)
There are a STANDART SAP JOB that delete this entries. Maybe you can create a varian of this job customizing your retention time.
RSBCS_REORG
Check this sap notes out:
Note 773226 - Deleting transmission requests from the queue delete old records in sosts,
Notes 966854: Reorganization u2013 New Report and 1003894: RSBCS_REORG Corrections.
---------------------
Check if the system in which you are testing is the development / production system, by making a select query on T000 table.
If development system
"Do nothing
elseif production system
Call function module to send email.
-----------------------
I didn't make any changes in the objects related to SOST. All the changes mentioned above are made in the custom transactions/programs which send out the e-mails. The logic is used just before populating the receiver IDs of the e-mails.
----------------------
I had faced a similar requirement and I had to do some code changes to achieve it. We used the below approach.
1) Use function module own_logical_system_get to get the system on which the program is running.
2) Put in a check to see if the logical system value retrieved belong to a production or a non- production system.
3) Depending on the logical system, you can change the e-mail id of the receiver to a test id or end user's email id.
--------------------------
Tags: email | Outlook | SOST | SCOT | Pause emails in SAP | RSCONN01 | Email Handling in test Environment |How to restrict flow of mails for certain set of users from SAP system in SOST ||Email is not triggering in the SOST