To test that ApplicationImpersonation access is working, configure SOAPe with the auth details and impersonation header, and then send a suitable EWS request (e.g. GetFolder for Inbox).

# Testing service account access

1. Select the SOAP URL tab and enter the correct EWS endpoint (select Office 365 for Office 365, or choose custom for on-premises servers).
2. Select the Authentication tab, choose Credentials, and then enter the credentials of the service account (the account that has been granted ApplicationImpersonation permissions).
3. Select the EWS Header tab, and enter the mailbox being impersonated in the appropriate textbox.  Ensure Primary SMTP Address is selected as the impersonation type.  Also on this tab the Exchange version should be set to the latest supported version for the Exchange server being accessed.
4. From the Tools menu (top-right), select EWS Tests->GetFolder->Inbox.  The request is sent as soon as you select this option.
5. The expected response will be HTTP 200 with information about the Inbox folder.  This shows that impersonation is working as expected.  Any other response should indicate an error.

# Testing OAuth application access

(To be completed)