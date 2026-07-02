Since Payara 5 is **stopped**, undeploy by editing the domain config, or start it briefly in a safe state.

Best/safest first: **backup the domain**.

```bash
sudo su - payara
cd /opt/payara5/glassfish/domains
cp -a domain1 domain1.backup.$(date +%F-%H%M)
```

Then check what apps are deployed:

```bash
grep -n "<application " domain1/config/domain.xml
```

To remove **all deployed apps manually**, edit:

```bash
nano domain1/config/domain.xml
```

Remove every full block like this:

```xml
<application ...>
    ...
</application>
```

Also remove matching references like:

```xml
<application-ref ref="job-management-tracking-system-5.9.0" .../>
<application-ref ref="job-management-tracking-system-6.0.0" .../>
```

They are usually under:

```xml
<server name="server" ...>
```

and possibly under cluster/server-config sections.

Then remove the deployed app files:

```bash
rm -rf domain1/applications/*
rm -rf domain1/generated/*
rm -rf domain1/osgi-cache/*
```

Now start Payara:

```bash
asadmin start-domain domain1
```

Check:

```bash
asadmin list-applications
```

It should return no JMTS apps, or no apps at all.

If Payara can start enough to accept `asadmin`, the cleaner method is:

```bash
asadmin start-domain domain1
asadmin list-applications
asadmin undeploy job-management-tracking-system-5.9.0
asadmin undeploy job-management-tracking-system-6.0.0
asadmin stop-domain domain1
```

But since your server was hanging while loading JMTS, the manual `domain.xml` cleanup is probably the better route.
