# Collaborative platform

## Testing
All tests should be in `collaborative-platform/tests/` directory, under path according to path of testing module, eg. tests for: 
```
collaborative-platform/src/collaborative_platform/apps/close_reading/annotator.py
```
should be in:
```
collaborative-platform/tests/collaborative_platform/apps/close_reading/test_annotator.py
```

All tests should be written with `pytest` framework.

To correctly import something from `/src` to file with test, you need to install this module locally:
1. In console go to `collaborative-platform` main directory.
2. Run in console:
```
pip install -e .
```
Then you can import something by:
```
from collaborative_platform.apps.close_reading.annotator import something
```