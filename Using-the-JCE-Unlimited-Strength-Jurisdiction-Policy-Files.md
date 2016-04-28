Both OpenJDK Zulu and Oracle Java require extra steps to enable the Unlimited Strength Cryptography.

### for OpenJDK Zulu

### Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files for Oracle
> This set of instructions assumes that you are using the first method from [[Switching to the Oracle JVM]] to use the Oracle JVM for running your container.

To add the JCE Unlimited Strength Jurisdiction Policy Files to your image, add the following `RUN` command as a step in your `Dockerfile` after the `RUN` steps that switch to the Oracle JVM.

```
RUN yum -y install unzip \
    && wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" \
    http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip \
    && echo "f3020a3922efd6626c2fff45695d527f34a8020e938a49292561f18ad1320b59  jce_policy-8.zip" | sha256sum -c - \
    && unzip -oj jce_policy-8.zip UnlimitedJCEPolicyJDK8/local_policy.jar -d /opt/jre-home/jre/lib/security/ \
    && unzip -oj jce_policy-8.zip UnlimitedJCEPolicyJDK8/US_export_policy.jar -d /opt/jre-home/jre/lib/security/ \
    && rm jce_policy-8.zip \
    && chmod -R 640 /opt/jre-home/jre/lib/security/ \
    && chown -R root:jetty /opt/jre-home/jre/lib/security/    
```
