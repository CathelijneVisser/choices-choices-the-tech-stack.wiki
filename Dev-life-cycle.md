## Analyseren
Ik heb angular gekozen als framework en sanity als CMS om mee te onderzoeken deze sprint. Ik heb in overleg met het groepje ervoor gezorgd dat iedereen in het groepje andere keuzes gemaakt heeft.

Ik heb een project board opgezet met een todo list zodat ik overzicht heb in welke taken ik allemaal moet doen en wat al gedaan is.
https://github.com/users/CathelijneVisser/projects/4

## Bouwen
### Angular instaleren
![image](https://github.com/CathelijneVisser/choices-choices-the-tech-stack/assets/112855711/cf868113-6a7b-4b5a-8d9c-ad1f72321096)

Ik ben begonnen met angular instaleren, ik had eerst een error dat mijn laptop geen script kon runnen dit heb ik opgelost door 
```js
set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Get-ExecutionPolicy
```
in mijn terminal in te voeren.

Daarna moest ik ervoor zorgen dat angular geen nieuw project maakte maar in de current github repository ging dit heb ik gedaan met.

```js
ng new ocean-cleanup --minimal true --skip-tests true
```
Daarna heb ik de files uit de folders gehaalt en die verwijdert.

Met dit command kan ik nieuwe componenten maken.
```js
ng g c {naam component}
```

### Sanity instaleren en koppelen


```js
npm create sanity@latest -- --template clean --create-project "Sanity Project" --dataset production
```

Om de API te koppelen moet ik node fetch instaleren.

```js
npm install node-fetch
```

## Integreren


## Testen


## Bronnen

### Angular 

Luuk Brauckmann

https://angular.io/quick-start

https://www.sanity.io/exchange/framework=angular

https://www.c-sharpcorner.com/article/how-to-fix-ps1-can-not-be-loaded-because-running-scripts-is-disabled-on-this-sys/#:~:text=This%20error%20occurs%20when%20your,the%20PowerShell%20with%20administrative%20rights.

https://stackoverflow.com/questions/41190144/angular-cli-for-existing-github-project

https://www.youtube.com/watch?v=TC1oVXlVE3M&ab_channel=Simplilearn

https://angular.io/tutorial

https://angular.io/cli


### Sanity

https://www.sanity.io/answers/how-to-fetch-data-from-an-external-api-for-a-custom-component-in-sanity-io-

https://www.sanity.io/docs/create-a-schema-and-configure-sanity-studio

https://www.sanity.io/guides/guide-importing-data-from-external-sources

https://www.npmjs.com/package/node-fetch#installation

https://www.sanity.io/docs/connect-your-content#c9024b135361

https://www.sanity.io/docs/schema-field-types

https://www.sanity.io/docs/string-type