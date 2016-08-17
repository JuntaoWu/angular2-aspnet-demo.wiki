`@Component({`
    `selector: "toh-app",`
    `template: ``
        `<div><toh-nav></toh-nav></div>`
        `<div id="page-wrapper">`
            `<router-outlet></router-outlet>`
        `</div>`
    ``,`
    `directives: [ROUTER_DIRECTIVES],`
    `providers: [ROUTER_PROVIDERS]`
`})`
`export class AppComponent implements OnInit {`

`}`

Consider the code pcs above. We're defining an AppComponent as our root Component.
1. First of all, We'll put a <toh-app> in our index.html. This will be the host page of AppComponent.
`<body>`
    `<toh-app>`
        `Loading...`
    `</toh-app>`

    `<script src="lib/jquery/dist/jquery.js"></script>`
    `<script src="lib/bootstrap/dist/js/bootstrap.js"></script>`
    `<script src="lib/raphael/raphael.js"></script>`
    `<script src="lib/morrisjs/morris.js"></script>`

    `<script src="js/system.config.js"></script>`
    `<script>`
        `System.import('./main.js')`
            `.catch(function (err) {`
                `console.error.bind(console)`
            `});`
    `</script>`
`</body>`

2. Sencondly, the AppComponent now become the host of NavComponent & RouterOutlet. Let's focus the NavComponent.
Note that the child component(NavComponent) has a selector 'toh-nav', which appeared in its parent's template.
For all those direct nested component, this is the most simple way.

`import { Component } from "@angular/core";`

`@Component({`
    `selector: "toh-nav",`
    `templateUrl: "app/shared/nav/nav.html"`
`})`
`export class NavComponent {`

`}`

3. Now we should put the NavComponent into the Host Component(AppComponent here), as below:
`@Component({`
    `selector: "toh-app",`
    `template: ``
        `...`
    ``,`
    `directives: [ROUTER_DIRECTIVES, NavComponent],`
    `providers: [ROUTER_PROVIDERS]`
`})`
Remember, every Component is a Directive. No wonder we need put it in the directives array here.