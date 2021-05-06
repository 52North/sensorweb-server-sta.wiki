# Concept

The [UFZ](https://www.ufz.de/) provides its Observation-data in a custom `Aggregata API`. This extension embeds this API transparently inside an STA interface.

## Notes:

- Only a subset of STA funtionality is supported for the `/Observations` endpoint
- A special set of query Parameters is needed as the request needs to be translated into a request to the Aggregata API which needs special parameters
- As the Aggregata API needs Authentication/Authorization, a token needs to be provided during runtime (via `application.yml`)

## Architecture Diagram:

*TODO*

## Current Status:

Progress can be tracked in the branch `develop`

## Further information

Feel free to contact us directly if you have any questions/additions: Contact Information can be found on our website [here](https://52north.org/research/research-labs/sensor-web/)