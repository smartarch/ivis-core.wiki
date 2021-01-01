# Introduction
Tasks and Jobs are entities used for data processing. With them it is possible to write custom programs to process existing data or gather additional data from other resources. A task is the element containing code, files and definition of parameters. A task itself can't be run. For code execution a creation of a job is required. The job specifies all the required parameters and allows to setup execution related options.

## Task
Each task has a type (e.g. Python). Based on its type it is handled accordingly. Generally tasks with different programming languages will have different type. Task can also have a subtype. For example two different subtypes may have different libraries available. As IVIS currently supports only Python for tasks this categorizations may change with incoming requirements.

## Job
A job holds configuration for a task. There can be multiple jobs for the same task each with their own settings and parameters. A job can be run and we can set trigger conditions to automate execution.

# Triggers
The framework provides UI for coding and mechanism for running jobs when given conditions are met. Such conditions include:

    Periodic trigger - run job once every set period of time
    Signal set trigger - run if new data are added to selected signal set
    Minimal interval - on execution command job runs only if set interval has passed since the last run
    Delay - on execution command job waits given period of time before running

## Tasks API
This section describes the task API for communication with IVIS core.

### Primary attributes 
Each job once stared receives attributes in json format on the standard input, file descriptor 0. Example of data:
```json
{
  "params": {
    "sigSet": "example_set",
    "ts_signal": "ts",
    "source_signal": "source"
  },
  "entities": {
    "signalSets": {
      "example_set": {
        "index": "signal_set_1",
        "name": "Example set",
        "namespace": 1
      }
    },
    "signals": {
      "example_set": {
        "source": {
          "field": "s1",
          "name": "Source of values",
          "namespace": 1
        },
        "ts": {
          "field": "s2",
          "name": "Timestamp",
          "namespace": 1
        }
      }
    }
  },
  "state": {
    "created_set": {
      "index": "signal_set_2",
      "type": "_doc",
      "fields": {
        "created_signal": "s3"
      }
    }
  },
  "es": {
    "host": "localhost",
    "port": "9200"
  }
}
```
There are 4 main JSON objects in incoming data: 
- `params`
- `entities`
- `state`
- `es`

`params` are parameters from the job being run that were set previously in GUI of the job's settings page. It is always a pair of parameter's identifier and selected value.
 
`entities` have 2 JSON objects, `signalSets` and `signals`. Each signal set found in the parameters of the job is listed in the `signalSets` under his CID with 3 properties, `index`, that is corresponding index in the ElasticSearch, `name` and `namespace`. Each signal found in the parameters is listed in the `signals` object under CID of the signal set it belongs to under its CID with 3 properties, `field`, that is field in ElasticSearch in the index of its signal set, `name` and `namespace`.

`state` is job's state stored in the ElasticSearch. Content of `state` depends completely on what is stored there in the job's code. More on that later. 

`es` contains information about ElasticSearch instance. Under `host` is host's address and under `port` is port it is listening on.

### Job requests
Job can send request to the IVIS core. Requests are accepted on the file descriptor 3 in JSON format and answer is received on the standard input.  There are 2 types of requests job can send:
- `store_state` 
- `create_signals`

`store_state` will request storing given state. This state is received on each run start in `state` object mentioned previously. `create_signals` will request creating new signal set and signals.
Example of a `store_state` request:
 ```json
{
  "id": 1,
  "type": "store_state",
  "state": {
    "index": "signal_set_2",
    "type": "_doc",
    "fields": {
      "created_signal": "s3"
    }
  }
}
```
and received answer:
```json
{
  "id": 1
}
```
Each request has `type`, either `store_state` or `create_signals`, that determines requested action. If there is `id` present in the request it will be copied to the answer unless the JSON format was incorrect. If there is no `error` present, request succeeded. Otherwise `error` with error message will be present in the answer:
```json
{
  "id": 1,
  "error": "Request failed"
}
```
In the `store_state` request everything in `state` object will be stored.

`create_signals` request looks like this:
```json
{
  "type": "create_signals",
  "signalSets": {
      "cid" : "created_set",
      "name" : "Example set" ,
      "namespace": 1,
      "description" : "Documentation example signal set" ,
      "signals": [
        {
          "cid": "created_signal",
          "name": "Example signal",
          "description": "Documentation example signal set",
          "namespace": 1,
          "type": "text",
          "indexed": false,
          "settings": {} 
        }       
      ]
  }
}
```
and received answer:
```json
{
  "created_set": {
    "index": "signal_set_2",
    "type": "_doc",
    "fields": {
      "created_signal": "s3"
     }
  }
}
```
It is possible to request multiple signal sets at once:
```json
{
  "type": "create_signals",
  "signalSets": [
    {
      "cid" : "created_set1",
      "namespace": 1,
      "signals": [
      ]
    },
    {
      "cid" : "created_set2",
      "namespace": 1,
      "signals": [
      ]
    }
  ]
}
```
answer:
```json
{
  "created_set1": {
    "index": "signal_set_23",
    "type": "_doc",
    "fields": {
     }
  },
  "created_set2": {
    "index": "signal_set_24",
    "type": "_doc",
    "fields": {
     }
  }
}
```

It is also possible to request creation of signals in an existing signal set:
```json
{
  "type": "create_signals",
  "signals": {
    "existing_signal_set_cid": [
      {
        "cid": "created_signal",
        "name": "Example signal",
        "description": "Documentation example signal set",
        "namespace": 1,
        "type": "text",
        "indexed": false,
        "settings": {} 
      }   
    ]   
  }
}
```
answer:
```json
{
  "existing_signal_set_cid": {
    "index": "signal_set_16",
    "type": "_doc",
    "fields": {
      "created_signal": "s25"
     }
  }
}
```