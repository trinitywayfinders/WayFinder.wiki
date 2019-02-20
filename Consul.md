# Setup
consul agent -server -bootstrap-expect 1 -data-dir consul -config-dir consul -client 0.0.0.0

# Registering
curl -X PUT -d '{"Name":"TestSv3"}' http://35.242.176.105:8500/v1/agent/service/register