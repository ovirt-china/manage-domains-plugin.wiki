#Where to put servlet's files ?
##Looking for the `WEB-INF` folder

```sh
[root@ply ovirt-engine]# find / -type d -name 'WEB-INF'
/var/lib/tomcat6/webapps/candlepin/WEB-INF
/usr/share/ovirt-engine/engine.ear/restapi.war/WEB-INF
/usr/share/ovirt-engine/engine.ear/root.war/WEB-INF
/usr/share/ovirt-engine/engine.ear/webadmin.war/WEB-INF
/usr/share/ovirt-engine/engine.ear/userportal.war/WEB-INF
/home/ply/nexus-2.8.1-01/nexus/WEB-INF
/home/ply/ovirt-engine/frontend/webadmin/modules/webadmin/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/frontend/webadmin/modules/userportal-gwtp/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/backend/manager/modules/restapi/webapp/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/backend/manager/modules/root/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/backend/manager/modules/welcome/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/backend/manager/modules/services/src/main/webapp/WEB-INF
/home/ply/ovirt-engine/backend/manager/modules/docs/src/main/webapp/WEB-INF
You have new mail in /var/spool/mail/root
```

##Looking for the `classes` folder
```sh
[root@ply ovirt-engine]# find / -type d -name 'classes'
/var/lib/tomcat6/webapps/candlepin/WEB-INF/classes
/usr/share/foreman-installer/modules/mysql/spec/classes
/usr/share/foreman-installer/modules/postgresql/spec/unit/classes
/usr/share/foreman-installer/modules/passenger/spec/classes
/usr/share/foreman-installer/modules/dns/spec/classes
/usr/share/foreman-installer/modules/foreman_proxy/spec/classes
/usr/share/foreman-installer/modules/stdlib/spec/classes
/usr/share/foreman-installer/modules/foreman/spec/classes
/usr/share/foreman-installer/modules/xinetd/spec/classes
/usr/share/foreman-installer/modules/puppet/spec/classes
/usr/share/ovirt-engine/engine.ear/root.war/WEB-INF/classes
/usr/share/puppet/ext/regexp_nodes/classes
/usr/lib/ruby/gems/1.8/doc/highline-1.4.0/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/oauth-0.4.7/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/sinatra-1.0/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/rake-0.8.7/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/rest-client-1.6.1/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/rack-test-0.5.4/rdoc/classes
/usr/lib/ruby/gems/1.8/doc/rack-1.1.0/rdoc/classes
/home/ply/nexus-2.8.1-01/nexus/WEB-INF/classes
/home/ply/ovirt-engine/backend/manager/modules/restapi/jaxrs/target/classes
/home/ply/ovirt-engine/backend/manager/modules/restapi/types/target/classes
/home/ply/ovirt-engine/backend/manager/modules/restapi/interface/definition/target/classes
/home/ply/ovirt-engine/backend/manager/modules/restapi/interface/common/jaxrs/target/classes
/home/ply/ovirt-engine/backend/manager/modules/builtin-extensions/target/classes
/home/ply/ovirt-engine/backend/manager/modules/searchbackend/target/classes
/home/ply/ovirt-engine/backend/manager/modules/vdsbroker/target/classes
/home/ply/ovirt-engine/backend/manager/modules/branding/target/classes
/home/ply/ovirt-engine/backend/manager/modules/bll/target/classes
/home/ply/ovirt-engine/backend/manager/modules/dal/target/classes
/home/ply/ovirt-engine/backend/manager/modules/aaa/target/classes
/home/ply/ovirt-engine/backend/manager/modules/common/target/classes
/home/ply/ovirt-engine/backend/manager/modules/utils/target/classes
/home/ply/ovirt-engine/backend/manager/modules/scheduler/target/classes
/opt/rh/ruby193/root/usr/share/puppet/ext/regexp_nodes/classes
```

# Where is the web.xml file ?
```sh
[root@ply classes]# find / -type f -name 'web.xml'
/var/lib/tomcat6/webapps/candlepin/WEB-INF/web.xml
/etc/tomcat6/web.xml
/usr/share/ovirt-engine/engine.ear/restapi.war/WEB-INF/web.xml
/usr/share/ovirt-engine/engine.ear/root.war/WEB-INF/web.xml
/usr/share/ovirt-engine/engine.ear/webadmin.war/WEB-INF/web.xml
/usr/share/ovirt-engine/engine.ear/userportal.war/WEB-INF/web.xml
/home/ply/nexus-2.8.1-01/nexus/WEB-INF/web.xml
/home/ply/ovirt-engine/frontend/webadmin/modules/webadmin/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/frontend/webadmin/modules/userportal-gwtp/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/backend/manager/modules/restapi/webapp/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/backend/manager/modules/root/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/backend/manager/modules/welcome/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/backend/manager/modules/services/src/main/webapp/WEB-INF/web.xml
/home/ply/ovirt-engine/backend/manager/modules/docs/src/main/webapp/WEB-INF/web.xml
```