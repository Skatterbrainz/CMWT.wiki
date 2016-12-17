## Frequently Asked Questions

1. What is CMWT?

    CMWT is short for "Configuration Manager Web Tools".  It is a web-interface to a Microsoft System Center Configuration Manager (SCCM) site, to augment the fat-client Administration Console provided by SCCM.  It is not intended to replace the console, only to offload common tasks for easier access (and some additional features).  It also provides features to manage Active Directory objects such as Users, Groups, and provides reporting for domain objects, containers, OU's, domain controllers, and schema attributes.

2. How is CMWT developed?

    CMWT is written in Active Server Pages (ASP) using VBScript, XHTML, Javascript, and CSS. It leverages other API's such as ADO/SQL, ADSI/LDAP, WMI, and Windows Scripting Host.

3. Why ASP?

    Why not?  It still works.

4. Does CMWT add noticeable impact on SCCM site performance?

    No.

5. How does CMWT connect with SCCM and Active Directory?

    With regards to SCCM, CMWT uses SQL for all read operations, and WMI (SMS Provider) for all write operations.  For Active Directory read and write operations, CMWT uses direct ADSI/Secure-LDAP.

6. Is CMWT Open Source?  If so, under what type of license?

    Yes. MIT.

7. Is there any warranty or support coverage?

    No.  I still have a day job.  However, if you email me I usually respond within a few hours or a business day at the longest.  I don't have any intention of leaving you alone with a problem that prevents you from using CMWT as it was intended, but I can't provide immediate response guarantees either.

8. Is there a road map for future updates or changes?

    Yes, but it's wide open to community input.

9. What tools were used to build this crap?

    Notepad++, PowerPoint (for the little graphic icons), and a functional SCCM site.

10. Is CMWT fully documented?

    Not yet.  Function and Sub headings have been placed, but not completely filled-out.
    When I get time (and sleep) I will go through and finish that after the bulk of the features are ready.

11. What if I start seeing performance impacts from CMWT?

    Review your SCCM site server configuration and make sure it complies with Microsoft's stated recommendations
    for system requirements (processor, memory, disks, software, etc.).
    
    If you notice that doing a manual IIS application pool recycle improves the performance, consider setting a 
    lower value on the automatic Recycling in IIS.  To do this, right-click on the CMWT application pool and 
    click Recycling..., and bump the number of minutes down to something like 60 (one hour).  Not really a "fix"
    but more of a band aid.  Please report this to me if you run into it often?

12. What future plans exist for CMWT?

    Who knows. That's part of the excitement.  In the short-term, I will continue adding and improving features, 
    fixing bugs and will soon work on cleaning up the code.  Then documentation is after that.  In the long-term,
    I really don't know.  Maybe, if time permits, convert it to an ASP.NET project.  But I need to win the lottery first.

Thank you!