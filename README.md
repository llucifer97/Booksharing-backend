# Booksharing-backend
backend for book-sharing app
Fontend : https://github.com/llucifer97/Booksharing
Ran the checks in Grafana Explore (Platform Metric Store, InfluxQL). Findings:
1. jvm.buffer.count exists in the store. 34 other dev apps (e.g. actuals) publish it with fresh data. Queries require an application tag filter and an explicit time filter, so SELECT * ... WHERE $timeFilter is rejected.
2. Our app (marketplacesecuritygateway) has no jvm.buffer.count series in the last 7 days, in dev. A regex search on security|gateway|marketplace also returned nothing.
3. The legacy buffers.direct.count series for our app stopped about 26 hours ago, so we're now emitting no JVM metrics at all.
4. The dashboard is not the problem. Don't rewrite panel queries yet.
Please debug why the OTEL agent isn't exporting for this app:
* Is the Runtime Connector OTEL agent actually attached? Check the Dockerfile ENTRYPOINT/JAVA_TOOL_OPTIONS for -javaagent, and that our build.gradle changes didn't remove it.
* Is the application tag set correctly (OTEL_SERVICE_NAME / spring.application.name) as marketplacesecuritygateway?
* Are the exporter env vars or application.yml OTEL settings correct? Compare against a working app like actuals.
* Did the Micrometer removal drop any config the agent depended on?
After it emits, I'll verify with SELECT last("value") FROM "jvm.buffer.count" WHERE "application" = 'marketplacesecuritygateway' AND time > now() - 1h.

//

Dashboard uses OTEL jvm.buffer.count for JVM panels, but some panels (e.g. "JVM Buffer Count") may still point to legacy buffers.*. Don't remove Influx export yet. Do the legacy metrics migration to OtelMetricsPublisher first, keep Influx export until I confirm in Grafana that no panel depends on legacy measurements, then remove it.
