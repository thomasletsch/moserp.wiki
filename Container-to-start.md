MOs Erp consists of a collection of micro services. Each can be started in a docker container.

## Basic Services
### MONGO
For a non-dev environment you should use an external path for the mongo data files!

    docker run --name mos_erp_mongo -P -d mongo:3.1
    MONGO_URL=`docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mos_erp_mongo`:27017
    echo MONGO_URL: $MONGO_URL

### Open LDAP
For a non-dev environment you should use an external path for the ldap data files!
Access the LDAP through: base DN="dc=moserp,dc=org", user DN="cn=admin,dc=moserp,dc=org", password="Nosfols6"

    docker run --name mos_erp_directory -P -e LDAP_ORGANISATION="Mos Erp" -e LDAP_DOMAIN="moserp.org" -e LDAP_ADMIN_PASSWORD="Nosfols6" -d osixia/openldap
    LDAP_URL=`docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mos_erp_directory`:389
    echo LDAP_URL: $LDAP_URL
    LDAP_PASSWORD=Nosfols6

## Cloud Services
#### Eureka Service Registry
Derived from https://github.com/spring-cloud-samples/eureka. Changed JVM memory footprint to 256M.
The service registry runs on the local network to make it easy to be accessed from the outside.

    docker run --name mos_erp_service_registry -P --net=host -e SPRING_PROFILES_ACTIVE="docker" -d moserp/eureka-server
    #EUREKA_URL=`docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mos_erp_service_registry`:8761
    EUREKA_URL=`hostname`:8761
    echo EUREKA_URL: $EUREKA_URL

### Spring Cloud Config Server
Currently not used very much. Points the the https://github.com/thomasletsch/moserp_config_repo.

    docker run --name mos_erp_config_service -P --net=host -e EUREKA_URL=${EUREKA_URL} -e SPRING_PROFILES_ACTIVE="docker" -d moserp/config-server

The config server will register itself in the Eureka registry. Please note that this takes about 30sec, only after that period of time a Mos Erp Service can access the address of the config service in the registry.
## Mos Erp Services

    docker run --name mos_erp_environment -P --net=host -e LDAP_URL=${LDAP_URL} -e LDAP_PASSWORD=${LDAP_PASSWORD} -e EUREKA_URL=${EUREKA_URL} -e SPRING_PROFILES_ACTIVE="docker" -d moserp/environment
    docker run --name mos_erp_facility -P --net=host -e LDAP_URL=${LDAP_URL} -e LDAP_PASSWORD=${LDAP_PASSWORD} -e EUREKA_URL=${EUREKA_URL} -e SPRING_PROFILES_ACTIVE="docker" -d moserp/facility
    docker run --name mos_erp_product -P --net=host -e LDAP_URL=${LDAP_URL} -e LDAP_PASSWORD=${LDAP_PASSWORD} -e EUREKA_URL=${EUREKA_URL} -e SPRING_PROFILES_ACTIVE="docker" -d moserp/product
    docker run --name mos_erp_inventory -P --net=host -e LDAP_URL=${LDAP_URL} -e LDAP_PASSWORD=${LDAP_PASSWORD} -e EUREKA_URL=${EUREKA_URL} -e SPRING_PROFILES_ACTIVE="docker" -d moserp/inventory
