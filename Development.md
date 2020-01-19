With docker and a helper script, it is extremely easy to deploy a test environment.

## Prerequisites
* Docker and docker-compose
* npm

## Starting environment and running tests
```
cd test
./reset-env.sh
npm run silent-test-ci
```