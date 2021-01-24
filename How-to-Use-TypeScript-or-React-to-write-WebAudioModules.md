# Use TypeScript / React to write WebAudioModules

This document will guide developers to develop WebAudio Modules using TypeScript and/or React.

The WebAudio Module SDK provides TypeScript definition files along with JavaScript files. 

You can import the `WebAudioModule` interface, the abstract class with no implementation `AbstractWebAudioModule`, and all the relative type definitions from `packages/sdk/src/api`:

```TypeScript
import { WebAudioModule, AbstractWebAudioModule, WamEvent, WamDescriptor } from "wamsdk/src/api";
```

The SDK also provides implementation of the `WebAudioModule` interface under `packages/sdk/src/WebAudioModule.js`, which is also included in the module's main export.

```TypeScript
import { WebAudioModule } from "wamsdk";
```

The `WebAudioModule` has generics that pre-define some properties of the module. When extending the class or implementing the interface, please use following syntax:

```TypeScript
class MyWAM extends WebAudioModule<MyAudioNode> {
}
```

Here, as declared in the TypeScript definition file `interface WebAudioModule<Node extends WamNode = WamNode>`, this first generic should extend `WamNode`, and is by default `WamNode` if omitted. This type will be the `WebAudioModule`'s `audioNode` property and `createAudioNode` methods' type.

```TypeScript
declare class MyAudioNode extends GainNode {} // For example
declare class MyWAM extends WebAudioModule<MyAudioNode> {
    get audioNode(): MyAudioNode;
    createAudioNode(): Promise<MyAudioNode>;
}
```

It is quite simple to use React Component as the GUI of a `WebAudioModule`. The developer just need to prepare and override the `createGui` method to let it return an `HTMLElement` promise that mount the React Component.

As an example:

```JavaScript React
class MyWAM extends WebAudioModule<MyAudioNode> {
    async createGui() {
        const div = document.createElement("div");
        ReactDOM.render(<ModuleGUI wamInstance={wamInstance} />, div);
        return div;
    }
}
```