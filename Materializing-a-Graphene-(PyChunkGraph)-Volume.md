To create archival flat segmentations of a dynamic proofreading volume (these can be discerned with a cloud path that starts with `graphene://`, they are backed by the PyChunkGraph), all you need is Igneous!  

Graphene is not well integrated into the CLI, so for the initial transfer, you should use the scripting interface.

## Creating the initial materialization

First create the bucket where the data will be stored and an SQS queue (if needed) to populate tasks into. Then run the following script with your parameter choices plugged in. Below we used minnie65 as an example. Pick a timepoint to render and express that datetime in UNIX seconds. Select a chunk size and a compression mode (options: `raw`, `compressed_segmentation`, `compresso`, and `crackle`). Shard parameters will be automatically computed based on the default memory target of 3.5GB uncompressed (this is configurable).

There are two functions below. xfer65 and xfer65_l2. The former will render the root IDs (current global state of proofreading). The latter specifies `stop_layer=2` and will render the L2 aggregates (which will be a grid of small cubes of proofread data).

Most of the time you'll want to pick "compressed_segmentation" for the encoding as it is backwards compatible with all neuroglancer viewers. "compresso" is compatible with Neuroglancer viewers updated since mid-2021 and is much smaller in file size. "crackle" is smaller still (and has other features too), but the viewer is more experimental.

```python
import igneous.task_creation as tc 
from taskqueue import TaskQueue

# 2024-01-22T08:10:01.497934 UTC
TIMESTAMP = 1705911001

def xfer65():
  return tc.create_image_shard_transfer_tasks(
    src_layer_path="graphene://https://MY_URL", 
    dst_layer_path="gs://MY_BUCKET/", 
    chunk_size=(128, 128, 32), 
    fill_missing=False, 
    translate=(0,0,0), 
    bounds=None, 
    mip=0,
    encoding="compressed_segmentation", 
    agglomerate=True,
    timestamp=TIMESTAMP, 
    clean_info=True,
  )

def xfer65_l2():
  return tc.create_image_shard_transfer_tasks(
    src_layer_path="graphene://https://MY_URL", 
    dst_layer_path="gs://MY_BUCKET/l2/", 
    chunk_size=(128, 128, 32), 
    fill_missing=False, 
    translate=(0,0,0), 
    bounds=None, 
    mip=0,
    encoding="compresso", 
    agglomerate=True,
    timestamp=TIMESTAMP, 
    clean_info=True,
    stop_layer=2,
  )

tasks = xfer65()
tq = TaskQueue("sqs://my-igneous-queue")
tq.insert(tasks)
```

Once you've populated the queue, run Igneous, either locally or in the cloud, to pull tasks from the queue and transfer image shards to the destination bucket.

```
igneous --parallel 8 execute -x sqs://my-igneous-queue
```






