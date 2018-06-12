## This page documents the format and API of an encoding
An encoding is produced as a user works through the encoding activity

#### The encoding body looks very similar to the FormSpec, where the key,values simply get replaced with responses.
A Group type will simply point to the questions is contains.
A control type key will be replaced with the value.
An array type will become a group, where responses receive auto-generated keys. (this is useful in conflict resolution)
```typescript
const personalInfoForm = {
  title: 'Personal Info'
  type: 'group'
  fields: {
    name: { type: 'text', placeholder: 'Enter Your Name...' },
    age: { type: 'number', placeholder: 'How old are you?' }, 
    siblings: { 
      type: 'list', 
      prompt: 'List out all of your siblings' 
      listItem: { type: 'text', placeholder: "Sibling Full Name.." }
    }
  }
}
```
After encoding the spec above, the resulting encoding will look like this:
```typescript
const personalInfoData = {
  name: "Chris Rocco",
  age: 21, 
  siblings: {
    'fj0werq': 'Alison Rocco'
    'v9374h': 'James Overstreet'
  }
}
```