# Nagare

Nagare is a small text language for architecture diagrams and charts, and the Go engine that renders it to SVG. Diagrams live in version control next to the code they describe, change in the same commit, and get reviewed like code.

```nagare
@layout(w:760,h:200)

cli:Terminal@render
engine:Rectangle@nagare
out:Rectangle@svg

@cli(x:10,y:20,w:380,h:150)
@render(title: "terminal", command: "nagare -input app.nagare -output app.svg")

@engine(x:425,y:70,w:140,h:50)
@nagare(title: "Nagare")

@out(x:600,y:70,w:150,h:50)
@svg(title: "app.svg")

cli.e --> engine.w
engine.e --> out.w
```

A diagram is a list of components (Browser, VM, Server, Database, MessageQueue, CDN, APIGateway, Terminal and more) with positions, nesting, and arrows between them. Every component comes from one visual system, with light and dark themes, and Nagare picks which sides to join from where the components sit. Actions such as a database read or write can be timed to animate the diagram in plain SVG, with no script.

The same engine draws charts: line, dashed, bar and marker series, stacked bars, dates on the x axis and durations on the y axis.

There are three ways to use it:

- **CLI**: render a `.nagare` file to an `.svg`.
- **HTTP server**: post diagram text to `/render`; the server also hosts a playground with a live preview.
- **Go library**: `nagare.RenderToSVG(code)` inside your own tools.

Nagare is a project of its own. [Gengo](/projects/gengo.html), the generator that builds this site, integrates it: any `nagare` code block in a post becomes an inline SVG at build time, so there is no exported image to keep in sync. The diagram above is one.

[Nagare on GitHub](https://github.com/saasuke-labs/nagare)
