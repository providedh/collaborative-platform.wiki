# Collaborative platform

## Elasticsearch
### Installation
#### Ubuntu 18.04
Install and run Elasticsearch according to this article:
https://linuxize.com/post/how-to-install-elasticsearch-on-ubuntu-18-04/

### Initialization

* If you use Virtualenv, activate it:
    ```
    $ source path/to/virtualenv/bin/activate
    ```

* Run Django shell:
    ```
    $ cd path/to/project/collaborative-platform/src/collaborative_platform/
    $ python manage.py shell
    ```

* Copy whole content from `.../apps/index_and_search/initialize.py`, paste it in Django shell and `Enter`.


## Periodical tasks
To start executing periodic tasks, you need to run Celery Beat:
1. In console go to `collaborative-platform/src/collaborative_platform/` directory
2. Run in console:
    ```
    celery -A collaborative_platform worker -B -l DEBUG -E
    ```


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

To correctly import something from `src/` directory to file with test, you need to install this module locally:
1. In console go to `collaborative-platform/` (repository main directory)
2. Run in console:
    ```
    pip install -e .
    ```
Then you can import something by:
```
from collaborative_platform.apps.close_reading.annotator import something
```