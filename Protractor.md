## Protractor Best Practices

### Locators

// Problem: Whenever your html is changed (removed id, different class, or another model name), your tests are going to break.

// Solution: Use additional locators - data hooks. HTML data attributes(a-test) that are set to the relevant and significant parts of the page that are used in the test.

✨ **a-test** is a unique attribute to find elements in e2e tests. 

```javascript
// Usage in page-object: 
// element(by.aTest('attributeValue')); 
// element.all(by.aTestAll('attributeValue'));

const SINGLE_LOCATOR = 'aTest';
const MULTI_LOCATOR = 'aTestAll';

addATestAttrLocator();

// define new locator
function addATestAttrLocator() {
  by.addLocator(SINGLE_LOCATOR, function(attributeValue, optParentElement) {
    let using = optParentElement || document;
    return using.querySelector("[a-test='" + attributeValue + "']");
  });

  by.addLocator(MULTI_LOCATOR, function(attributeValue, optParentElement) {
    let using = optParentElement || document;
    return using.querySelectorAll("[a-test='" + attributeValue + "']");
  });
}
```

### Пример:

```javascript
this.clientId = (clientApp) => clientApp.element(by.aTest('client-id'))
this.editAppButton = (clientApp) => clientApp.element(by.aTest('open-edit-modal'));
```
```html
<input a-test="client-id">
<buttton a-test="open-edit-modal">
```

Если много елементов одинаковых - тогда **aTestAll**

```javascript
this.redirectUriInputs = element.all(by.aTestAll('redirect-uri'))

getRedirectUris() { 
  return this.redirectUriInputs.map(uri => uri.getAttribute('value'))
}
```
```html
<input *ngFor="uri in redirectUries" a-test="'redirect-uri">
```