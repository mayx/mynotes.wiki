After creating the embedded OUs on the Azure Active Directory Domain Service (AADDS), next step is to retrieve the OU from the server using ldap.

So I created a ubuntu 18.04 VM on the same VN and subnet as the domain service, and installed ldap-utils on the vm. Then I ran the following command:

`
yma@ymavmlinux1:~$ ./ldaptest -D admin1@mitbbs888outlook.onmicrosoft.com -w Peng09091234 -H ldap://mitbbs888.onmicrosoft.com/ou=ymafiles,ou=files
,dc=mitbbs888,dc=onmicrosoft,dc=com
# whoami: u:MITBBS888\admin1
# 1 entries found.
dn: ou=ymafiles,ou=files,dc=mitbbs888,dc=onmicrosoft,dc=com
[objectClass 3]: top
[objectClass 18]: organizationalUnit
[cn 9]: Yanrui Ma
[ou 8]: YmaFiles
[distinguishedName 55]: OU=YmaFiles,OU=Files,DC=mitbbs888,DC=onmicrosoft,DC=com
[instanceType 1]: 4
[whenCreated 17]: 20200602222513.0Z
[whenChanged 17]: 20200603182352.0Z
[uSNCreated 5]: 41559
[uSNChanged 5]: 60581
[name 8]: YmaFiles
[objectGUID 16]: -:SC`a?
[objectCategory 84]: CN=Organizational-Unit,CN=Schema,CN=Configuration,DC=mitbbs888,DC=onmicrosoft,DC=com
[dSCorePropagationData 17]: 20200602222513.0Z
[dSCorePropagationData 17]: 20200602222513.0Z
[dSCorePropagationData 17]: 16010101000000.0Z
`