Hi Friends, This is Lakshman here.

As part of the Series **"Angular Best Practices".**

Today, We will **Implement Resolver for your angular app**.

## Pre-requisites:

The pre-requisites are

- Node.JS - [Click Here](https://nodejs.org/en/download/)
- Angular CLI - [Click Here](https://cli.angular.io/)
- VS Code - [Click Here](https://code.visualstudio.com)
- Creeate Resolver - [Click Here](https://angular.io/cli/generate#resolver-command)
- Angular Snippets (Version 11) [Click Here](https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2)

For Code Editor its **VS Code**.

# **What is Resolver**

In Angular Application, every page requires some information to display it.

By Default, every developer call service to fetch some information to display in OnInit Function inside Component.

Most people forgot about Resolver itself. It helps our application to way better than you think.

Service & Resolver has to be like bread & butter to Solve Data dependencies on Page Load.

## **Things to know**

- By default, we have the option to Create Resolver via Angular-CLI after cli version 11.0.5 or greater.
- Add Angular Snippets from Extension Marketplace.
- Each Resolver can have only one resolve method.

## **Things to do**,

- The Only thing to do is **Use it**.
- Create Resolver and map with routes in Routing.
- Add Resolver to Providers in Module.

## Implementation:

#### Step 1: Create Resolver File

To Create via Angular CLI Commands if CLI version is 11.0.5 or greater:

```terminal
ng g resolver <your-module>/<your-resolver>
```

To Create Snippets Commands:

```typescript
a - resolver;
```

The Below code will be generated,

```typescript
import { Injectable } from "@angular/core";
import { Resolve, ActivatedRouteSnapshot } from "@angular/router";
import { Observable } from "rxjs";

@Injectable({ providedIn: "root" })
export class YourResolver implements Resolve<any> {
  resolve(route: ActivatedRouteSnapshot): Observable<any> | Promise<any> | any {
    return;
  }
}
```

Replace the **resolve** method with below code:

```typescript

    constructor(private service: YourService) { }

    resolve(route: ActivatedRouteSnapshot): Observable<any> | Promise<any> | any {
        return forkJoin([
            this.service.getService()
        ]).pipe(
            map(allResponses => {
                return {
                    List: allResponses[allResponses.length - 1]
                };
            })
        );
    }
```

#### Step 2: Declare Your Resolver as Providers.

Then Add Your Resolver in <your>.module.ts File.

```typescript
import { YourResolver } from './hello.resolver';
...
@NgModule({
 ...
 providers: [
    YourResolver
  ]
...
```

#### Step 3: Add Your Resolver as Routing.

Add below Code on <your>-routing.module.ts

```typescript
const routes: Routes = [
  {
    path: "your",
    component: YourComponent,
    data: { title: "Your List Module" },
    resolve: { responses: YourResolver },
  },
];
```

#### Step 4: Consume the Data in Component

In Component to Consume the Data add the below code,

```typescript
 YourList: Your[] = [];

  constructor(..., private route: ActivatedRoute) { }


  ngOnInit(): void {
    this.PageLoad();
  }

  PageLoad() {
    this.YourList = this.route.snapshot.data.responses['List'];
  }

```

Once all the steps completed.

We can start using this resolver to Fetch the Data required to load the module.

That wrap up the **Implementation process of Resolver in Angular**

You may also access to **source** on GitHub by [Click Here](https://github.com/lakshmansha/ngAngularPractices/tree/resolver)

On-road head, we will discuss a lot of things.

**Looking forward to your comments and share your feedback**.

Until that, I am Lakshman, Signing Off.
