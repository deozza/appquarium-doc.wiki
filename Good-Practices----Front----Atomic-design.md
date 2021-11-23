# Good practices for the visuals : The atomic design

To keep the code relative to the visuals organized, easily maintainable and reusable, scalable, we apply the principles of the atomic design pattern. 

## Definition

## Benefits

* __organization__ : all the components are stored in the `components` folder, according to their nature, their scope and their use cases
* __reusability__ : to use a component, you only need to import it, create its modele object to configure it and use it in the HTML template
* __customization__ : customization of a component is done thanks to an object passed to it. 
* __security__ : the component is tuned to work a certain way. If the object passed to it is not valid, the code won't compile
* __scalability__ : 

## How it works

A component is made of 2 files : a `.vue` template and a `.ts` model. 

The `.vue` template is used to code the visual part of the component. In there, you add the required `HTML` and `CSS` . It's also in there you add methods to trigger when a particular action is executed by the user.

### Simple example : a paragraph component

Here is an example of a template for a simple component, a paragraph : 

```vue
<script lang="ts">
import BaseParagraphModel from "./BaseParagraphModel";
export default {
  name: "BaseParagraphVue",
  props: {
    baseParagraphModel: {
      type: BaseParagraphModel,
      required: true
    }
  }
}
</script>
<template>
  <p :class="baseParagraphModel.style">{{baseParagraphModel.content}}</p>
</template>


<style scoped>
    .light {
        color: black;
    }
    .dark {
        color: white;
    }
    .primary {
        color: var(--primary_text);
    }
    .secondary {
        color: var(--secondary_text);
    }
    .success {
        color: var(--success_text);
    }
    .danger {
        color: var(--danger_text);
    }
    .warning {
        color: var(--warning_text);
    }
    .info {
        color: var(--info_text);
    }
</style>
```

The visual customization of that template is handled by a `.ts` model file. The model is a simple `TypeScript` file, with 1 or more members.

Here is an example of a model for said paragraph component :

```ts
export default class BaseParagraphModel {
    content: string | any
    style: string

    constructor(content: string | any, style: string = 'light',additionalClass: string = '') {
        this.content = content

        const EXPECTED_STYLES: Array<string> = [
            'light',
            'dark',
            'success',
            'danger',
            'warning',
            'info'
        ]

        if(EXPECTED_STYLES.includes(style) === false){
            throw Error("Style '"+style+"' is not a valid style for BaseParagraphModel")
        }
        this.style = style
    }
}
``` 

In this example, you can see 2 properties are used to configure the template : 

* __content__ : the actual text the paragraph should display
* __style__ : which `CSS` style should apply to the component. Note that the value of this property is checked in the constructor. If it does not meet one the expected styles, an error is thrown and the code does not compile

Static type checking is also mandatory to assure the good behaviour inside a component.

### How to use a component in a page

In order to use a component inside a page, you need to import the related `.vue` template and its `.ts` model. 

```vue
<script lang="ts">
import Vue from 'vue'
import BaseParagraph from "~/components/atoms/typography/paragraph/BaseParagraph.vue";
import BaseParagraphModel from "~/components/atoms/typography/paragraph/BaseParagraphModel";
export default Vue.extend({
  components: {
    BaseParagraph
  }
})
</script>
```

Then, in the `data()` methods of a page, you create a new object from the model, with the desired values for its properties. 

```vue

<script lang="ts">
import Vue from 'vue'
import BaseParagraph from "~/components/atoms/typography/paragraph/BaseParagraph.vue";
import BaseParagraphModel from "~/components/atoms/typography/paragraph/BaseParagraphModel";
export default Vue.extend({
  components: {
    BaseParagraph
  },
  data(){
    const helloWorldParagraph: BaseParagraphModel = new BaseParagraphModel('Hello World !', 'success')
  }
})
</script>
```

Once the object is done, send it in to the page template. 


```vue

<script lang="ts">
import Vue from 'vue'
import BaseParagraph from "~/components/atoms/typography/paragraph/BaseParagraph.vue";
import BaseParagraphModel from "~/components/atoms/typography/paragraph/BaseParagraphModel";
export default Vue.extend({
  components: {
    BaseParagraph
  },
  data(){
    const helloWorldParagraph: BaseParagraphModel = new BaseParagraphModel('Hello World !', 'success')
    
    return {
      helloWorldParagraph: helloWorldParagraph
    }

  }
})
</script>
```

Finally, use the template in the `HTML` of the page and pass it the model as a props.

```vue
<template>
  <BaseParagraph :base-paragraph-model="helloWorldParagraph" />
</template>

<script lang="ts">
import Vue from 'vue'
import BaseParagraph from "~/components/atoms/typography/paragraph/BaseParagraph.vue";
import BaseParagraphModel from "~/components/atoms/typography/paragraph/BaseParagraphModel";
export default Vue.extend({
  components: {
    BaseParagraph
  },
  data(){
    const helloWorldParagraph: BaseParagraphModel = new BaseParagraphModel('Hello World !', 'success')
    
    return {
      helloWorldParagraph: helloWorldParagraph
    }

  }
})
</script>
```

### Rules to create a component

#### Naming conventions

If a template file is made to be customized and reused through the app, prefix its name with `Base` . Its `name` vue property should have the suffix `Vue`. In order to distinguish the components templates of the pages templates.

A model must have a `Model` suffix to its name.

#### Is it an atom or a molecule ?

If the component is a simple and a unique `HTML` part, it is a molecule. It is not possible to reduce its size by refactoring it. Think of a paragraph or a header. It is impossible to reduce a header, therefore it is an atom.

If the component is complex and requires multiple small `HTML` parts, it is a molecule. Think of a form. A form is composed of, at least, an input component and a button component. These two are atoms. Together, they become a form molecule. 

#### Locations

All the components of an app must be stored in the `/components` folder. An atom is located in the `/components/atoms` folder while a molecule is located in the `/components/molecules/` folder. 

You must create a folder by component. In each folder of a component are stored its `.vue` template and its `.ts` model.

When multiple components are of the same family, you can create a parent folder to group them. For example, you can group the paragraph and the header atoms in the typography parent folder.

```
.
└── src/
    └── components/
        ├── atoms/
        │   ├── typography/
        │   │   └── header/
        │   │       ├── BaseHeader.vue
        │   │       └── BaseHeaderModel.ts
        │   └── button/
        │       ├── BaseButton.vue
        │       └── BaseButtonModel.ts
        └── molecules/
            └── loginForm/
                └── LoginForm.vue
```