There are several different ways to create or modify AppLocker Rules. You can use either AppLocker Local Group Policy, Group Policy Management or Local Security Policy Editor. Use whichever editor that best meets your organization or individual needs.

# Create AppLocker Rules
1.  Within AppLocker, right click the ruile collection of the perferred rule (EXE and DLL, Windows Installer, Packaged Apps, Scripts) to create the desired rule and then click **Create New Rule**

     ![Create New Rule](https://github.com/user-attachments/assets/8dff8008-bf9d-48ca-ac02-4f2cbfd44cf9)

2.  Click **Allow** or **Deny** to allow or deny the files contained within the rule.

3.  Click **Select** in the **Select User or Group** box, type the appropriate group or user and then click **OK**

4.  Click **Next**

5.  Click the appropriate rule condition for this rule. You can choose from **Publisher**, **Path**, or **File Hash** and then click **Next**.

     ![Conditions](https://github.com/user-attachments/assets/38e34856-cafa-49b5-826e-b72f8dd1e1dc)

6.  Depending on the rule condition selected, there are different procedures:
    -   Publisher Condition: Click **Browse** to select the file to extract publisher information from. To edit the publisher information, select the **Use custom values** check box and then edit the values. Then click **Next**

     ![Publisher](https://github.com/user-attachments/assets/30b4e546-afc5-4845-98e4-60f0bae66d35)

    -   Path Condition: Click **Browse Folders...** or **Browse Files...** and then navigate to and select the desired path to be controlled or type the full path into the **Path** box. Then click **Next**.

     ![Path](https://github.com/user-attachments/assets/f651366d-f0a2-4064-a921-73d8a1ca7870)

    -   File Hash Condition: Click **Browse Folders...** or **Browse Files...** and then navigate to and select the desired Folder or Files to be controlled. Then click **Next**.

     ![File Hash](https://github.com/user-attachments/assets/6ea9abe2-7e3f-448a-965a-2aec9f902a77)

## Optional Steps
1.  On the **Exceptions** page, specify the publisher or path to exclude from the rule, and then click **Next**. (Note: You cannot create exceptions for File Hash rules)

2.  In the **Name** box, tpye a name to identify the rule.

3.  In the **Description** box, type a description that explains the purpose of this rule.

4.  Click **Create**.

# Edit AppLocker Rules
The **Properties** dialog box displays several different tabs based on the primary condition of the rile. A rule with a *publisher* primary condition includes the **General**, **Publisher**, and **Exception** tabs. The **Exceptions** tab is not displayed for rules with a primary condition set to *file hash*. A rule with a *path* primary condition includes the **General**, **Path**, and **Exceptions** tabs. A rule with the *file hash* primary condition includes the **General** and **File Hash** tabs.

It is not recommended to edit the AppLocker rule collection while it is being enforced in Group Policy since making changes to live policies may result in unexpected behaviors. THe following sections explain the details on each tab:

### General Tab
On the General Tab, administrators can change the name, description, action (bewteen Allow or Deny), and/or user or group to which the rule applies.

     ![Rule Properties](https://github.com/user-attachments/assets/b91c79a5-8a8b-4175-964a-fe518951109d)

### Publisher Tab
The publisher tab is only available for rules that have publisher conditions. On the Publisher tab, administrators can modify the publisher name, the product name, the file name, and or the file version to which the rule may apply.

     ![Publisher tab](https://github.com/user-attachments/assets/4c342283-acfc-4d06-93e9-a0b2dcac2410)

### Path Tab
The Path tab is only available for rules that have path conditions. On the Path tab, administrators can change the file or folder to which a rule applies.

     ![Path Tab for Path Rule Properties](https://github.com/user-attachments/assets/ba46990a-b72f-4578-8b30-3437e792cc70)

### File Hash Tab
The File Hash tab is available when File Hash is selected as the rule condition. On the File Hash tab, adminstrators can add, remove, or change the file(s) that are affected by the rule.

     ![File Hash Tab in File Hash Properties](https://github.com/user-attachments/assets/df81a238-3b73-4d26-93c3-58a90d6a42d3)

### Exceptions Tab
On the Exceptions tab, administrators can add or edit file or folders that are excluded from the respective rule. As mentioned before, the Exception tab is not available for File Hash rules.

     ![Exceptions Tab](https://github.com/user-attachments/assets/ef038946-8f67-401a-b5f6-9680e9086b03)

## Editing Publisher Rules
To edit publisher rules:

1.  Within the AppLocker Group Policy Editor, click the appropriate rule collection, right click the desired Publisher rule to edit, and then select **Properties**

     ![Right-Click Publisher Rule](https://github.com/user-attachments/assets/63a266ec-7864-4900-94d3-9ea0c74d384d)

2.  Click the appropriate tab to edit the rule properties
    -   Click the **General** tab to change the rule name, description, action (Allow or Deny), and/or security group/user for which the rule should apply
    -   Click the **Publisher** tab to configure the common name, product name, file name, and/or file version(s) for which the publisher rule condition should apply
    -   Click the **Exceptions** tab to create, remove, or edit exceptions to the rule
    -   When updating the rule is complete, click **OK**

## Editing File Hash Rules
To edit File Hash rules:

1.  Within the AppLocker Group Policy Editor, click the appropriate rule collection, right click the desired File Hash rule to edit, and then select **Properties**

     ![Select File Hash Rule](https://github.com/user-attachments/assets/c1970e8c-9c69-44a5-a1d4-0acacfbc2db8)

2.  Click the appropriate tab to edit the rule properties
    -   Click the **General** tab to change the rule name, description, action (Allow or Deny), and/or security group/user for which the rule should apply
    -   Click the **File Hash** tab to configure the files that should be controlled by this rule. Use the **Browse Files...** button to add a specific file or the **Browse Folders...** button to add all files in a specific folder
    -   When updating the rule is complete, click **OK**

## Edting Path Rules
To edit Path rules:

1.  Within the AppLocker Group Policy Editor, click the appropriate rule collection, right click the desired Path rule to edit, and then select **Properties**

     ![Select Properties for Path Rule](https://github.com/user-attachments/assets/6d0e9364-6f97-47b4-9780-e396b9ca25c2)

2.  Click the appropriate tab to edit the rule properties
    -   Click the **General** tab to change the rule name, description, action (Allow or Deny), and/or security group/user for which the rule should apply
    -   Click the **Path** tab to configure the path that should be controlled by this rule. Use the **Browse Files...** button to add a specific file or the **Browse Folders...** button to add a folder
    -   Click the **Exceptions** tab to create, remove, or edit exceptions to the rule
    -   When updating the rule is complete, click **OK**

# Deleting AppLocker Rules
To delete a rule:

1.  Within the AppLocker Group Policy Editor, click the appropriate rule collection, right click the desired rule to delete, and then select **Delete**

     ![Delete AppLocker Rule](https://github.com/user-attachments/assets/2f4ab7b5-2eb1-42c0-b62c-9cc75bb83b98)

2.  A dialog box will pop up asking to confirm deletion of the rule. Select **Yes** to confirm deletion and delete the rule.
