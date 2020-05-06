# Requirements

(Examples)

* Can load plugin from URL
* Can read description of plugin prior to instantiation
* Can instantiate audio processing node for plugin
* Can instantiate GUI for plugin
* Can get plugin's metadata set programmatically with the API method getMetadata for example. See [metadata plugin tester](https://wasabi.i3s.unice.fr/WebAudioPluginBank/testers/SDKshow.html) and also this [plugin API tester](https://wasabi.i3s.unice.fr/WebAudioPluginBank/testers/test2.html) tested for mandatory methods in the API (most of them inherited from SDK)
   * Can iterate list of parameters in plugin
   * Can get type of parameter (discrete, continuous, etc.), see for example [Juce param class hierarchy](https://docs.juce.com/master/classAudioProcessorParameter.html)
   * Can set value with sample-rate accuracy  
