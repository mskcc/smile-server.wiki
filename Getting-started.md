Note: this page is a work in progress but is meant to get someone started with running a local instance of the whole SMILE network of services. 

Overview of repositories:

Docker images are available for the following SMILE repositories:
- [request-filter](https://github.com/mskcc/smile-request-filter)
- [label-generator](https://github.com/mskcc/smile-label-generator)
- [smile-server (cmo-metadb docker img)](https://github.com/mskcc/smile-server)
- [consistency-checker](https://github.com/mskcc/smile-consistency-checker)
- [cpt-gateway](https://github.com/mskcc/smile-cpt-gateway)


TODO:
- [ ] Overview, links to all public repositories
- [ ] Links out to neo4j, docker/docker-compose, nats + nats-jetstream
- [ ] Example docker-compose commands
- [ ] Example config for `jetstream.conf` and setting up consumers and streams
- [ ] Simplified diagram for how the SMILE services are connected (see images made for Software for Science presentation)