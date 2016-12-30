# Introduction

JAlgoArena is easily extensible thanks to it's design. You can easily develop new judge agent, supporting new programming language or just doing the judgement in a different way.

# API

There is couple of requirements which has to be met - so the judge agent can be easily plugged-in into existing architecture:
* it has to expose REST API which has enabled CORS
* they all should return JSON objects
* they have to follow pre-specified schema for JSON objects

## ```/problems/{id}/submit``` 
* POST
 * Accepts - ```text/plain```
 * Produces - ```application/json```
* this is main endpoint which serves UI to pass user source code for judgement. It assumes that you can recognize languages you support and handle them
* it produces JudgeResult json object, which is result of judgement. See below the schema

### JudgeResult

### StatusCode
It's one of the below values:
* ACCEPTED - everything is fine and submission is accepted
* WRONG_ANSWER - one of the test cases didn't succeed
* COMPILE_ERROR - there is compilation/syntax error
* RUNTIME_ERROR - there is runtime error
* TIME_LIMIT_EXCEEDED - time limit is exceeded, solutions takes too long to execute
* MEMORY_LIMIT_EXCEEDED - memory limit is exceeded, solutions takes too much memory to execute
