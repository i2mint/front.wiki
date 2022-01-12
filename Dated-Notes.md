# TW 2022-01-12

Major refactor of [front](https://github.com/i2mint/front). 
Moved most of it's contents to [streamlitfront](https://github.com/i2mint/streamlitfront) and 
[opyratorfront](https://github.com/i2mint/opyratorfront), 
adapting readmes, setup.cfg and "tests" accordingly. 

All three CIs pass.

Note that the tests are cursory. Only unit tests or placeholders to verify dependencies. 
**TODO: Think of different ways to test** (quicker but deeper for now, and what a more significant test tool might look like in the future
-- see the section on "User Story Test Driven Development" below)


# TW 2022-01-10

Some utils to seed the py_to_pydantic effort: https://github.com/i2mint/front/blob/cd2c073ed5308c483619d722077f32e0d1404b43/front/scrap/py2pydantic.py#L2

To do this:

```python
>>> from i2.tests.objects_for_testing import formula1
>>> test_func_to_pyd_model_of_inputs(formula1)
>>> pyd_model = func_to_pyd_model_of_inputs(formula1)
>>> pyd_model
<class 'pydantic.main.formula1'>
>>> from i2 import Sig
>>> Sig(formula1)
<Sig (w, /, x: float, y=1, *, z: int = 1)>
>>> Sig(pyd_model)
<Sig (*, w: Any, x: float, z: int = 1, y: int = 1) -> None>
```

# TW 2022-01-07

## USTDD: User Story Test Driven Development

Consider the two user stories:
* As a user, I can make an audio classification model trained on tagged audio data (and get confirmation that it's been done)
* As a user, I can run an audio classification model on some input audio

Here's some vacuously working code:

```python
DFLT_MODEL = lambda *args, **kwargs: "catch_all_tag"  # this model systematically returns a catch all tag
DFLT_TRAINER = lambda *args, **kwargs: DFLT_MODEL  # this model 
DFLT_WITH_MODEL_ACTION = lambda *args, **kwargs: print("Done")

def train_audio_classification_model(
    audio, annotations, trainer=DFLT_TRAINER, with_model_action=DFLT_WITH_MODEL_ACTION, 
):
    audio = select_audio(...)
    annotation = select_annotations(...)
    model = trainer(audio, annotations)
    return with_model_action(model)

def run_model(audio, model):
    model = get_model(model)
    return model(audio)
```

From there, we want to be able to make and test alternative "fronts" (dispatches, interfaces, apps) 
for the user actions needed in in the user story, and test user story with these alternative fronts. 

Let's  on the `train_audio_classification_model` user story. 

```python
user_story_func = train_audio_classification_model
```

### action functions

The "action functions" 'train_audio_classification_model' uses, could be explicitly imported and specified:

```python
action_funcs = [select_audio, select_annotations, trainer, with_model_action] 
```

But if user story functions are required to be simple enough 
(e.g. only function calls, or function calls an assignments of returned values)
these could be extracted from the user_story_func itself (through AST)
Alternatively, we could user story in with some custom object that makes the requred action functions 
easier to extract.

### test the user story with data ...

```python
import pytest
core_tester = pytest.mark.parametrize(...)
core_test = core_tester(user_story_func)
```

### make web-service for needed user story actions

```python
ws = dispatch(action_funcs, kind='webservice')
```

The `ws` object here could have stuff like `ws.action_funcs_openapi_specs`, `ws.run()`, etc.

### deploy/publish the webservice

```python
deployed_ws = publish(ws, ...)
```

This `deployed_ws` could be the same as (or contain) `ws`, but 
with extra info about the deployment/publication

### make python binders from that 

```python
ws_action_funcs = dispatch(
    deployed_ws, kind='webservice_binders'
)
```

### and test the user story with web-service

Make a user_story_func version that uses the webservice through the language binders
That is, it uses the same code (text) as user_story_func, but sources it's action functions 
from `ws_action_funcs` (monkey-patching?)

Test it (with the same user story test, but using the `ws_action_funcs` function)

```python
ws_user_story_func = monkey_patch(user_story_func, ws_action_funcs)
ws_test = core_tester(ws_user_story_func)
```

### make UI for action functions (uses dispatched/published web-service)

```python
ui = dispatch(action_funcs, kind='ui')
```

### using selenium, and ui (or deployed_ui), translate action_funcs to their ui equivalents

```python
ui_action_funcs = dispatch(ui, kind='webservice_binders')
```

### make a ui version of the user story and test it

```python
ui_user_story_func = monkey_patch(user_story_func, ui_action_funcs)
ui_test = core_tester(ui_user_story_func)
```


# TW 2022-01-06

## Sprint proposal

Select a few existing apps that we have business-logic python code for, and buildup the tools to recreate their functionality semi-automatically, from the core python code.

Further notes/tasks:
- Note I said "functionality". This does not mean `front` needs to reproduce the same UI elements, layout, etc; 
it just needs to allow a user to complete the same user story through UI elements
- Ideally: Write user story tests for the (functionality of the) selected apps
- Select a priority/central app to start with, keeping in mind that the tools should work for the others too
- Time-box all efforts and take note of the difficulties/complexities, their reasons, possible solutions...
- Simplify the apps just enough to make the sprint feasible

## Related

As always, central to our effort here is `wrapped_obj = wrap_this(obj, wrapping_specs)`. 

For example, `opyrator` wants us to express what we need [as a function](https://github.com/ml-tooling/opyrator#compatible-functions) taking a single annotated 
`pydantic.BaseModel` input with an annotated return value also of the `pydantic.BaseModel` type. 
(Contrast this with a `flask` webservice that needs to take a `Request` object and return a `Response` object.)

Our point of departure is a set of python objects (say, sorta without loss of generality), some functions, 
that **should** (because it's a good principle) have been written without web-services, CLIs, or UIs in mind. 

How do we get to what `opyrator` wants? By writing separate code to get us there. 

How do we minimize boilerplate in doing so, and do so in a consistent and uniform manner? 
By trying to extract as many [declarative](https://en.wikipedia.org/wiki/Declarative_programming) aspects as possible.

For the `opyrator` target, I propose we use 
[i2.wrapper](https://github.com/i2mint/i2/blob/80502743e55fa44eb3e652f438595256be40cd73/i2/wrapper.py#L163)
to make source functions into a [opyrator compatible function](https://github.com/ml-tooling/opyrator#compatible-functions). 

This will require setting up input/output translation logic. See [i2.io_trans](https://github.com/i2mint/i2/blob/master/i2/io_trans.py), 
[i2.routing_forest](https://github.com/i2mint/i2/blob/master/i2/routing_forest.py) 
and [i2.switch_case_tree](https://github.com/i2mint/i2/blob/master/i2/switch_case_tree.py) for tools that can help doing this. 

We should familiarize ourselves with `pydantic` since it is an extremely popular package currently 
(though I do have reservations, mentioned below -- perhaps we can "datafy" that aspect too, 
meaning express the parameters of the `pydantic` objects in builtin python, and construct `pydantic` objects 
from there (allowing us to switch to a different container if we wish)). 

I've made some light `pydantic` like efforts in the past, in an effort to solve problems such as
- centralization of types, their names, their description
- add extra constraints to builtin types
- data validation (seeded here [viable](https://github.com/otosense/viable/))
- data generation (for testing) (see [forged](https://github.com/otosense/forged/) and [hum](https://github.com/otosense/hum/))

To mention a few: 
[i2.itypes](https://github.com/i2mint/i2/blob/3f078bea57ec7338bdf6dab727f6ed4a4300f780/i2/itypes.py#L1), 
and (intended to be a ledger for types used in audio recognition)
[atypes](https://github.com/otosense/atypes/).

There are some tools out there to infer types. 
Some of these do so by running code monitoring what functions are called and with what argument (types). 
This means that we can get help annotating functions in-so-far as we have test coverage!
Quite a positive alignment, since it motivates us further to cover code with tests. 

There's some code in [i2.footprints](https://i2mint.github.io/i2/_modules/i2/footprints.html#Tracker) 
that does some of this "dynamic monitoring" of code, but 
(1) the initial motivation of footprints was different (2) it's only at the POC level, 
and (3) there's third party code out there that might be more fitted for our purpose.

# TW 2022-01-05

[opyrator](https://github.com/ml-tooling/opyrator) 
uses [fastapi](https://fastapi.tiangolo.com/) for its http service needs. 
Read [this comparison of flask vs fastapi](https://learn.vonage.com/blog/2021/08/10/the-ultimate-face-off-flask-vs-fastapi/#). 

[fastapi](https://fastapi.tiangolo.com/) uses [pydantic](https://pydantic-docs.helpmanual.io/). 
That it (as far as I can tell) it relies on functions being pydantically annotated to be able to then extract the information it needs to
map python elements (input and return objects' names and values) to web service elements (including openAPI spec). 
It seems like [opyrator](https://github.com/ml-tooling/opyrator) assumes pydanticism too, to be able to get it's descriptions, 
numerical ranges (even the "step" of sliders), etc.

In short, I'd say we should put a bit of time getting familiar (by USING) the `pydantic`/`fastapi`/`opyrator` trinity, 
but time-boxed and keeping the goal (what and why) in mind.

I've been hearing about `pydantic` and `fastapi` for awhile, and it seems (1) extremely popular and (2) very much have an i2i flavor to it. 
In fact, I've been poking around it and it's "alternatives" (see below) for awhile, looking for solutions/inspirations for SoC solutions for typing, validation, transformation (includes serialization, RPC, ...), 
centralized-documentation, and any boilerplate reducing and correctness/completeness increasing means.

At this point, my critique of the trio under analysis here is that:
- they're heavy
- they're boilerplaty in that they require everything to be annotated with specify types

BUT... If we consider the annotation requirement as being the "long/explicit language", and develop the tools to 
allow these rich annotations to be separated (and reused!), then I'm more than okay with it. 
At least it allows us to not reinvent that long language, and the heaviness only affects the webservice/ui concerns -- not the core python code itself.


## Alternatives to contrast

### pydantic vs...

- Builtins: `dataclasses`, `typing` (namely `typing.Protocol`)
- [attrs](https://www.attrs.org/en/stable/) ([comparison](https://threeofwands.com/why-i-use-attrs-instead-of-pydantic/)]
- [marshmallow](https://marshmallow.readthedocs.io/en/stable/)
- [mypy](http://mypy-lang.org/)


### fastapi vs...

- [flask](https://flask.palletsprojects.com/en/2.0.x/) ([comparison](https://learn.vonage.com/blog/2021/08/10/the-ultimate-face-off-flask-vs-fastapi/#))
- bottle
- aiohttp

## Misc

Here are some good [examples](https://github.com/ml-tooling/opyrator#examples) for `opyrator` usage. 
The "playground" and "demos" didn't work for me, but the "Run this demo on your machine (click to expand...)" instructions did work for me (I tried the "Question Answering" one). 





# TW 2022-01-05

Get from functions to browser based UI semi-automatically, where:
- Service (web or js) is a separate concern — minimum: a front-ender can just use the web-service part of the app
- Service has a spec (like OpenAPI spec), so that language-binders can easily be made
Input/Output trans (io casting?) is separate and has boilerplate-reducing tooling (e.g. arg-name and type mapping), so that backend functions can be "pure" (no trace of the web-service or UI concerns)

Proposal: Use https://github.com/i2mint/front as to aggregate code, discussions, tools, as well as issues and wikis. 
front is now tied closely to streamlit, but the goal is that the ui be made as a replaceable layer/plugin just as flask, bottle and aiohttp are plugins for py2http. 

Our stuff on getting web-services from python functions:
- The new way: https://github.com/i2mint/py2http (see Steve and Valentin)
- A small "quick" layer on it: https://github.com/otosense/qh
- Older version: https://github.com/thorwhalen/py2api

Our stuff on getting UIs from python function
- python to streamlit UI app: https://github.com/i2mint/front
- DAG to app using streamlit: https://github.com/i2mint/dagapp
- python to dash UI app: https://github.com/i2mint/py2dash

Tool to (apparently) go from python functions (that are pydantic-typed) to UI, but with separable layers (web-service and web-service-specification (like OpenAPI?)): https://github.com/ml-tooling/opyrator


