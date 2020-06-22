### Affects on Python Functions Applications
Some customers may be unaware of the **"cardinality"="many"** setting in their function.json file, and if the EventHub trigger only handles a single event, this will **BREAK**. 
```python
import azure.functions as func

def main(event: func.EventHubEvent):
```
Since the event parameter now has a proper list of events, instead of a single event.

### How To Mitigate
In EventHub triggers **function.json**, change the **cardinality** to **one**.
Or change the EventHub trigger to process multiple events in one go.
from
```python
def main(event: func.EventHubEvent):
    event.get_body()
```
to
```python
def main(events: List[func.EventHubEvent]):
    for event in events:
        event.get_body()
```

Sorry for the inconvenience, if you have more questions related to this issue, please let me know and comment below.