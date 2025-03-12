This section details the rules that are present within the starter policy.

# Starter Executable Rules
 | Rule Name | Action | User or Group | Condition Type | Condition/Exception Value |
 | --- | --- | --- | --- | --- |
 | Allow Everyone to execute all files located in the Program Files folder | Allow | Everyone | Path | %PROGRAMFILES%\* |
 | Allow Everyone to execute all files located in the Windows folder | Allow | Everyone | Path | %WINDIR%\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\catroot2\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\drivers\color\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\PRINTERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\SERVERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Debug\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\PCHEALTH\ERRORREP\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Registration\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Temp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\tracing\\* |
 | Exception to the preceding rule<sup>1</sup> | | | Path Exception | %WINDIR%\tracing:* |
 | Allow Administrators to execute all files | Allow | BUILTIN\Administrators | Path | \* |
 | cmd.exe...<sup>2</sup> | Deny | Everyone | Publisher | \<FilePublisherCondition Publisher Name="O=MICROSOFT CORPORATION, L=REDMOND, S=WASHINGTON, C=US" ProductName="MICROSOFT (r) WINDOWS (r)" BinaryName="CMD.EXE"\> \<BinaryVersionRange LowSection=\* HighSection=\*/\> |

 1 This rule serves as an example rule to block ADS execution from path

 2 This rule serves as an example rule to show what a LOLBAS Deny rule for exes would look like

 # Starter Installer Rules
 | Rule Name | Action | User or Group | Condition Type | Condition/Exception Value |
 | --- | --- | --- | --- | --- |
 | Allow Everyone to run all Windows Installer files located in the Windows\Installer folder | Allow | Everyone | Path | %WINDIR%\Installer\\* |
 | Allow administrators to run all Windows Installer files | Allow | BUILTIN\Administrators | Path | \* |

 # Starter Script Rules
 | Rule Name | Action | User or Group | Condition Type | Condition/Exception Value |
 | --- | --- | --- | --- | --- |
 | Allow everyone to run all scripts located in the Program Files folder | Allow | Everyone | Path | %PROGRAMFILES%\\* | 
 | Allow everyone to run all scripts loacted in the Windows folder | Allow | Everyone | Path | %WINDIR%\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\catroot2\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\drivers\color\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\PRINTERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\SERVERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Debug\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\PCHEALTH\ERRORREP\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Registration\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Temp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\tracing\\* |
 | Allow Administrators to execute all files | Allow | BUILTIN\Administrators | Path | \* |
 | pubprn.vbs...<sup>3</sup> | Deny | Everyone | Hash | <FileHash Type="SHA256" Data=0x25... SourceFileName="pubprn.vbs" SourceFileLength="36884"> |

 3 This rule serves as an example rule to show what a LOLBAS Deny rule for scripts would look like

# Starter DLL Rules
 | Rule Name | Action | User or Group | Condition Type | Condition/Exception Value |
 | --- | --- | --- | --- | --- |
 | Allow Everyone to execute all files located in the Program Files folder | Allow | Everyone | Path | %PROGRAMFILES%\* |
 | Allow Everyone to execute all files located in the Windows folder | Allow | Everyone | Path | %WINDIR%\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\catroot2\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\drivers\color\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\PRINTERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\spool\SERVERS\\* |
 | Exception to the preceding rule | | | Path Exception | %SYSTEM32%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Debug\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\PCHEALTH\ERRORREP\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Registration\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\com\dmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\FxsTmp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\SysWOW64\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Tasks\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\Temp\\* |
 | Exception to the preceding rule | | | Path Exception | %WINDIR%\tracing\\* |
 | Allow Administrators to execute all files | Allow | BUILTIN\Administrators | Path | \* |
 | mshtml.dll...<sup>4</sup> | Deny | Everyone | Publisher | stuff here |

 4 This rule serves as an example rule to show what a LOLBAS Deny rule for DLLs would look like

 # Rules Targeting Administrators
It is recommended that users with adminsitrative privilieges only log in as an adminstrator when administrator tasks are performed. The administrative accounts should not be used while browsing the web or reading emails. Therefore, a non-administrative account should be created for everyday tasks for internet and email usage. The settings in the table below are the recommended generic AppLocker rules for preventing administrators from easily browsing the internet and reading email with administrative credentials. (Modify the policy to deny access to whichever web browsers and email clients that are applicable to your organization.)

## EXE Publisher Rules for Administrator Denial Rules
 | Rule Name | Action | User or Group | Publisher Signature | Product Name | File Name |
 | --- | --- | --- | --- | --- | --- |
 | Prevent Administrators from easily running Internet Explorer web browser | Deny | BUILTIN\Administrators | "O=MICROSOFT CORPORATION, L=REDMOND, S=WASHINGTON, C=US" | WINDOWS INTERNET EXPLORER | IEXPLORE.EXE | 
 | Prevent Administrators from easily running Outlook email client | Deny | BUILTIN\Administrators | "O=MICROSOFT CORPORATION, L= EDMOND, S=WASHINGTON, C=US" | MICROSOFT OFFICE OUTLOOK | OUTLOOK.EXE | 
 | Prevent Administrators from easily running Thunderbird email client | Deny | BUILTIN\Administrators | "O=MOZILLA MESSAGEING INC, L=MOUNTAINVIEW, S=CALIFORNIA, C=US" | THUNDERBIRD | THUNDERBIRD.EXE | 
 | Prevent Administrators from easily running Chrome web browser | Deny | BUILTIN\Administrators | "O=GOOGLE INC, L=MOUNTAINVIEW, S=CALIFORNIA, C=US" | GOOGLE CHROME | CHROME.EXE |
 | Prevent Administrators from easily running Firefox web browser | Deny | BUILTIN\Administrators | "O=MOZILLA MESSAGEING INC, L=MOUNTAINVIEW, S=CALIFORNIA, C=US" | FIREFOX | firefox.exe |
 | Prevent Administrators from easily running Opera web browser | Deny | BUILTIN\Administrators | "O=OPERA SOFTWARE ASA, S=OSLO, C=NO" | OPERA | opera.exe |
 | Prevent Administrators from easily running Safari web browser | Deny | BUILTIN\Administrators | "O=APPLE INC, L=CUPERTINO, S=CALIFORNIA, C=US" | SAFARI | safari.exe |