* LDAP based security: application.yml:  
       `ldap:`  
       `contextSource:`  
       `url: ldap://172.17.0.3:389/`  
       `userDn: cn=admin,dc=moserp,dc=org`  
       `password: Nosfols6`  
   
* Configure LDAP server with:   
  * BaseDN="dc=moserp,dc=org" (LDAP_DOMAIN="moserp.org")   
  * Admin user "admin" (default) and password "Nosfols6" (=> userDn="cn=admin,dc=moserp,dc=org")   
  * groups (as a base for all groups / roles):   
     `dn: ou=groups,dc=moserp,dc=org`  
     `objectclass: top`  
     `objectclass: organizationalUnit`  
     `ou: groups`  
   
  * users group:  
`       dn: cn=users,ou=groups,dc=moserp,dc=org`  
       `objectclass: top`  
       `objectclass: groupOfUniqueNames`  
       `cn: users`  
       `uniqueMember: uid=testuser,ou=people,dc=moserp,dc=org`  
   
  * people organisational unit:  
`       dn: ou=people,dc=moserp,dc=org`  
       `objectclass: top`  
       `objectclass: organizationalUnit`  
       `ou: people`  
   
  * testuser Test User:   
`       dn: uid=testuser,ou=people,,dc=moserp,dc=org`  
       `objectclass: top`  
       `objectclass: person`  
       `objectclass: organizationalPerson`  
       `objectclass: inetOrgPerson`  
       `cn: Test User`  
       `sn: Test`  
       `uid: testuser`  
       `userPassword:  <password>`  