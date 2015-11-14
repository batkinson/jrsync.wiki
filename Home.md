### Release process

```
# Set version to release version
mvn versions:set

# Deploy to staging nexus OSS repo
mvn -Prelease clean deploy

# Release staged repo (allows sync to central)
mvn -Prelease nexus-staging:release
```