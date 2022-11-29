* practice audio ML app making and highlight pain points
  * build up app adding functionality
  * dual: start from fully-functional app and cut down, hide controls etc.
  * change aspects (storage backend and format, visualization defaults, add factories)
  * key filter maker (with feedback)
* Be able to remove args easily (especially free args of partials)
  * Extend `FactoryFunc` to do this? (Note: we already have a partial extension (partialx))
* short language for configs (towards configuration approach)
* Have a DAG version of `ParametrizedPipe` (to use in app4_drill for example)
* repair output of bulk crudifier (no need to repair -- wasn't broken: Wasn't entering a name in save_name)
* move audio ML components to `know` (for now)
* generalize bulk crudifier (using `i2.wrapper`?)
* component for stores (be able to switch from local to s3 file system easily)
* Would be good to have sr of uploaded sounds (useful information for choosing chk_size)
  * In general: Want store element metadata
* A python object (or a few) for segmentation based on a (mono-dimension) sequence of scores. Also one or several front/ui components for it. This is an instance of smart chunker (really "segmenter").

