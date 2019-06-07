## Protractor Best Practices

### Locators

// Problem: Whenever your html is changed (removed id, different class, or another model name), your tests are going to break.

// Solution: Use additional locators - data hooks. HTML data attributes(a-test) that are set to the relevant and significant parts of the page that are used in the test.

✨ **z-test** is a unique attribute to find elements in e2e tests. 

```javascript
// Usage in page-object: 
// element(by.zTest('attributeValue')); 
// element.all(by.zTestAll('attributeValue'));

const SINGLE_LOCATOR = 'zTest';
const MULTI_LOCATOR = 'zTestAll';

addATestAttrLocator();

// define new locator
function addATestAttrLocator() {
  by.addLocator(SINGLE_LOCATOR, function(attributeValue, optParentElement) {
    let using = optParentElement || document;
    return using.querySelector("[z-test='" + attributeValue + "']");
  });

  by.addLocator(MULTI_LOCATOR, function(attributeValue, optParentElement) {
    let using = optParentElement || document;
    return using.querySelectorAll("[z-test='" + attributeValue + "']");
  });
}
```

### Пример:

```javascript
this.clientId = (clientApp) => clientApp.element(by.zTest('client-id'))
this.editAppButton = (clientApp) => clientApp.element(by.zTest('open-edit-modal'))
```
```html
<input z-test="client-id">
<buttton z-test="open-edit-modal">
```

Если много елементов одинаковых - тогда **zTestAll**

```javascript
this.redirectUriInputs = element.all(by.zTestAll('redirect-uri'))

getRedirectUris() { 
  return this.redirectUriInputs.map(uri => uri.getAttribute('value'))
}
```
```html
<input *ngFor="uri in redirectUries" z-test="'redirect-uri">
```