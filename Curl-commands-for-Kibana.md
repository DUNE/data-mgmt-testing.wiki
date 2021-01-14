<pre>
curl -X GET 'https://fifemon-es.fnal.gov/rucio-transfers-*/_search?q=event_type:transfer-done&size=100' | jq

curl -s -X GET 'https://fifemon-es.fnal.gov/sam-events-*/_search?q=process_id:*&size=10000' | jq 
</pre>
get data out of Kibana... 

The records themselves are in json["hits"]["hits"]

example record is 
<pre>
{
        "_index": "rucio-transfers-v0-2020.01",
        "_type": "logs",
        "_id": "3Mgtzm8BB7gmVRVECe_o",
        "_score": 1,
        "_source": {
          "host": {
            "name": "c5bb5a1b2c9f"
          },
          "state": "SUBMITTED",
          "created_at": "2020-01-22 16:54:10",
          "beat_origin": {
            "hostname": "c5bb5a1b2c9f",
            "name": "c5bb5a1b2c9f",
            "version": "6.3.0"
          },
          "request-id": "ead2b726556c43ca8e087c4ccc86df99",
          "scope": "np04_reco_keepup",
          "@version": "1",
          "src-rse-id": "a9780baae23e48359e2a84d3b19261ae",
          "external-host": "https://fts3-public.cern.ch:8446",
          "checksum-adler": "39a63ca8",
          "dst-rse": "RAL_ECHO",
          "kafka": {
            "consumer_group": "store_rucio_logstash_prod",
            "offset": 1339285,
            "topic": "ingest.rucio.transfers",
            "key": null,
            "partition": 0,
            "timestamp": 1579712055663
          },
          "request-type": "transfer",
          "@timestamp": "2020-01-22T16:54:10.000Z",
          "external-id": "cfc9ec96-3d37-11ea-917d-02163e00d613",
          "name": "np04_raw_run005809_0013_dl3_reco_13140023_0_20181109T183255.root",
          "bytes": 17811480111,
          "src-rse": "FNAL_DCACHE",
          "event_type": "transfer-submitted",
          "queued_at": "2020-01-22 16:54:10",
          "landscape": {
            "ingestIndex": "rucio_transfer",
            "ingestId": "",
            "ingestType": "rucio_transfer"
          },
          "activity": "User Subscriptions",
          "file-size": 17811480111
        }
      }
</pre>



