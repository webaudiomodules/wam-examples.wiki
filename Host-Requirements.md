# Requirements

(Examples)

* Can load plugin from URL
* Can read description of plugin prior to instantiation (descriptor.json at the root of URL)
   * Version (mandatory)
   * Plugin URL for documentation (optional)
   * thumbnail
   * name of the main class (optional) or can be inferred from Vendor name and Plugin name if not present
   * Vendor name (mandatory)
   * Plugin name (mandatory)
   * name (optional) of the main JS file (or bundle), defaults to main.js
   * Description (optional)
* Can instantiate audio processing node for plugin
* Can instantiate GUI for plugin
* Can get plugin's metadata set programmatically with the API method getMetadata for example. See [metadata plugin tester](https://wasabi.i3s.unice.fr/WebAudioPluginBank/testers/SDKshow.html) and also this [plugin API tester](https://wasabi.i3s.unice.fr/WebAudioPluginBank/testers/test2.html) tested for mandatory methods in the API (most of them inherited from SDK)
   * Can iterate list of parameters in plugin
   * Can get type of parameter (discrete, continuous, etc.), see for example [Juce param class hierarchy](https://docs.juce.com/master/classAudioProcessorParameter.html)
   * Can set value with sample-rate accuracy  
   * Can set the value of any param in standard way or normalized way (with values in range 0-1)
   * Can get the number of inputs and outputs
* Can ask a list of banks / patches
* Can set a patch (a preset, similar to a predefined state cf below)
* Can save/restore the state of a plugin (i.e when saving a host project). State = all parameter current values.
