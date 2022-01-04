# Main architecture

The goal is to get from python functions to a deployed UI that allows the user to interact with these functions, 
with as little boilerplate as possible (as many defaults as possible), and maximum configurability and separation of concerns.

At a minimum we want a developer to be able to take the app created, and replace the UI, reusing the web service and language layer component. 
Ideally, things are structured in such a way that (1) the UI replacement can be gradual/incremental and (2) service-to-ui logic can eventually be specified as configuration.

Starting with a set of python functions, we want to automatically generate:
* `web_service` and `open_api_specs` for this web service
* `http2lang`, a language binder (e.g. python or js functions calling the services)
* `ui`, a graphical user interface that will interact with the services
* `deploy`, a deployment container/process -- that is, something that can then be shared with others so they can try the UI out.


![image](https://user-images.githubusercontent.com/1906276/148126292-5ad88b74-7b19-46cf-aedf-ea5797073805.png)


# Appendix

## Graphviz for main architecture graph

```python
from graphviz import Digraph

Digraph(body="""
python_funcs, py2http_configs -> py2http -> web_service, open_api_specs
open_api_specs, http2lang_configs  -> http2lang -> lang_layer
lang_layer, service2ui_configs -> service2ui -> ui
ui, ui2deploy_configs -> ui2deploy -> deploy

py2http, http2lang, service2ui, ui2deploy [shape="box"]
python_funcs, py2http_configs, service2ui_configs, ui2deploy_configs [style=filled fillcolor="lightgrey"]

ws_backend, io_trans, url_and_json_schema -> py2http_configs
ws_backend, io_trans, url_and_json_schema [shape="none"]
ws_backend [label="ws_backend\n(e.g. flask, bottle, aiohttp, etc.)"]
io_trans [label="io_trans\n(how python types cast to ws types)"]
url_and_json_schema [label="url_and_json_schema\n(how to translate webrequest to python command)"]

language -> http2lang_configs
language [shape="none"]
language [label="language\n(e.g. python, js, etc.)"]

ui_backend, layout, navig -> service2ui_configs
ui_backend, layout, navig [shape="none"]
ui_backend [label="ui_backend\n(e.g. streamlit, dash, etc.)"]
layout [label="layout\n(rules for elements' layout)"]
navig [label="navig\n(rules for action order)"]

deploy_container -> ui2deploy_configs
deploy_container [shape="none"]
deploy_container [label="deploy_container\n(e.g. local_server, remote_server, docker)"]

""".split('\n'))
```