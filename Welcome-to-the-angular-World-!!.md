Welcome to the angular-4 wiki!

### Angular
1. Angular 2 is complete rewritten  
1. Angular 4 is backward compatible with angular 2 
1. Cross platform 
1. come up with testing capabilities. 

***


### Typescript 
1. Is supper set of Java Script.


***


### Components 
1. components are sections of user interface.  
1. An Angular application is a tree of Angular components  
1. class data can be display inside a component using string interpolation. {{}}

<a href="https://ibb.co/dbaFXF"><img src="https://preview.ibb.co/i0fhCF/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload my pictures</a><br />

### Services 
<a href="https://ibb.co/hL5kzv"><img src="https://preview.ibb.co/gnUCev/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload my pictures</a><br />

### 2 Main ways to install 
1. Angular CLI
1. Quickstart Seed 

<a href="https://ibb.co/dToDKv"><img src="https://preview.ibb.co/gezaXF/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload my pictures</a><br />

<a href="https://ibb.co/kC8xev"><img src="https://preview.ibb.co/hb5zsF/image.png" alt="image" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload my pictures</a><br />


## app.module.ts
**import { BrowserModule } from '@angular/platform-browser';**
**import { NgModule } from '@angular/core';**

**import { AppComponent } from './app.component';**

**@NgModule({**
  **//all components inject here**
  **declarations: [**
    **AppComponent**
  **],**
  **//modules inject here**
  **imports: [**
    **BrowserModule**
  **],**
  **//all services inject here**
  **providers: [],**
  **bootstrap: [AppComponent]**
**})**
**export class AppModule { }**

