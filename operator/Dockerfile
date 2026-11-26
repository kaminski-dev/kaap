# Pinned to a build that ships OpenJDK 21.0.13.1, the first JDK 21 release with the fix for CVE-2026-114938.
# Do not move this to a tag older than 1.23-7.
FROM registry.access.redhat.com/ubi8/openjdk-21:1.23-7

ENV LANGUAGE='en_US:en'

# We make four distinct layers so if there are application changes the library layers can be re-used
COPY --chown=185 target/quarkus-app/lib/ /deployments/lib/
COPY --chown=185 target/quarkus-app/*.jar /deployments/
COPY --chown=185 target/quarkus-app/app/ /deployments/app/
COPY --chown=185 target/quarkus-app/quarkus/ /deployments/quarkus/

EXPOSE 8080
USER 185

ENV JAVA_OPTS_APPEND="-Dquarkus.http.host=0.0.0.0 -Djava.util.logging.manager=org.jboss.logmanager.LogManager"
ENV JAVA_APP_JAR="/deployments/quarkus-run.jar"

WORKDIR /deployments
ENTRYPOINT [ "/bin/java", "-jar", "quarkus-run.jar" ]
