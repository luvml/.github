# luvml

**Pages, stylesheets, windows, documents and now machine code, written as typed Java lists instead of templates and strings.**

Nested Java calls that read like the thing they produce. The compiler checks the names and the nesting, the IDE renames and finds them, and loops, conditions and components are ordinary Java.

```java
var page = html(
    head(title("My App"), style(Styles.sheet())),
    body(
        div(id("app"), class_(container),      // attributes first
            h1("Welcome"),                     // then children
            p("Type-safe HTML in ", strong("Java"), "."))));

HtmlRenderer.asString(page);
```

```xml
<dependency>
    <groupId>io.github.luvml</groupId>
    <artifactId>luvml</artifactId>
    <version>2.7</version>
</dependency>
<dependency>
    <groupId>io.github.luvml</groupId>
    <artifactId>luvs</artifactId>
    <version>2.6</version>
</dependency>
```

Start with the [luvml tutorial](https://github.com/luvml/luvml/blob/main/luvml_tutorial.md), and add the others when you need them. Released libraries are on Maven Central under `io.github.luvml`, and need JDK 21 or later unless their README says otherwise.

## One idea, several languages

**HTML** with [luvml](https://github.com/luvml/luvml). A component is a method:

```java
static Frag_I<?> userList(List<String> names) {
    return ul(class_("users"), frags(names.stream().map(name -> li(name))));
}
```

**CSS** with [luvs](https://github.com/luvml/luvs). Class names are enum constants, so a misspelled one does not compile and a renamed one changes everywhere:

```java
enum Styles implements CssClass {
    container, card_title;

    static CssRules sheet() {
        return rules(
            container.____(max_width(px(600)), margin(rem(2), AUTO)),
            container.hover().____(box_shadow(ZERO, px(2), px(8), rgba(0, 0, 0, 0.1))),
            card_title.____(color("#1e40af"), font_weight(BOLD)));       // .card-title { ... }
    }
}
```

**The browser** with [luvtea](https://github.com/luvml/luvtea). The same view, compiled to JavaScript by TeaVM, with Java listeners. Change a field, and the page follows:

```java
class Counter {
    int count;
    Frag_I<?> view() {
        return div(p("Count: " + count), button(onclick(() -> count++), "+"));
    }
}

App.mount(document.getElementById("app"), new Counter()::view);
```

**Vue.js templates** with [luvue](https://github.com/luvml/luvue), when Vue runs the page:

```java
ul(li(vFor("todo in todos"), v$key("todo.id"), vClick("toggle(todo)"), "{{ todo.text }}"))
```

**Existing HTML** with [luvml-jsoup](https://github.com/luvml/luvml-jsoup): jsoup parses it, and your own elements come out as Java types:

```java
var converter = semanticElementConverter(def(ProductCard_E.class, ProductCard_E::new));
for (var card : converter.filter(Jsoup.parse(html), ProductCard_E.class)) System.out.println(card.sku());
```

**Word documents** with [luvdocx](https://github.com/luvml/luvdocx), over docx4j:

```java
addTo(doc, w_p(w_r(w_rPr(w_b(), w_color("1E40AF")), "Total: "), "900"));
```

**JavaFX** with [luvjfx](https://github.com/luvml/luvjfx), generated from the JavaFX API itself:

```java
var form = vbox().spacing(8).padding(16).nodes(
    label("Name"),
    textField().promptText("Your name"),
    button("Book").defaultButton(true).disable(formInvalid));
```

**Machine code** with luvasm, new and experimental. x86-64 instructions as a typed Java list: the Java compiler checks the grammar, a verifier refuses any memory access it cannot prove to stay inside its buffer, and the result is called like any Java object, inside the JVM or in a native program:

```java
var add = jit.link(fn(int64(), int64(), retI64, (x, y) -> code(
    block(mov(RAX, x), add(RAX, y)).ret())));

add.call(40L, 2L);   // 42
```

Needs JDK 25 and nothing else. The repository is not public yet, and it is not on Maven Central.

## CSS that lives with its component

Markup, class names and styles of one component can sit in one file, checked together:

```java
enum Card implements CssClass {
    card, card_header, card_body;

    static Frag_I<?> card(String title, Frag_I<?>... content) {
        return div(class_(card),
            div(class_(card_header), title),
            div(class_(card_body), frags(content)));
    }

    static CssRules styles() {
        return rules(
            card.____(
                background(WHITE),
                border_radius(px(8)),
                box_shadow(ZERO, px(2), px(8), rgba(0, 0, 0, 0.1))),
            card_header.____(padding(rem(1)), font_weight(BOLD)),
            card_body.____(padding(rem(1))));
    }
}
```

A whole page written this way: [luvs_example.md](https://github.com/luvml/luvs/blob/main/luvs_example.md).

## Repositories

| Repository | What it is | State |
|---|---|---|
| **[luvml](https://github.com/luvml/luvml)** | HTML, XHTML and XML | 2.7, active |
| **[luvs](https://github.com/luvml/luvs)** | CSS: every property, selectors, at-rules | 2.6, active; with luvml 2.7 |
| **[luvtea](https://github.com/luvml/luvtea)** | luvml in the browser, through TeaVM | `luvtea-dom` 2.6, active |
| **[luvtea-maven-plugin](https://github.com/luvml/luvtea-maven-plugin)** | `mvn luvtea:dev`: edit, save, the browser reloads | 2.6, active |
| **[luvue](https://github.com/luvml/luvue)** | Vue.js directives for luvml | 2.0, stable; declare luvml 2.7 with it |
| **[luvml-jsoup](https://github.com/luvml/luvml-jsoup)** | Parsed HTML as a typed luvml tree | 2.0, stable; declare luvml 2.7 with it |
| **[luvdocx](https://github.com/luvml/luvdocx)** | Word documents, over docx4j | 1.0, paragraphs and text; no tables yet |
| **[luvjfx](https://github.com/luvml/luvjfx)** | JavaFX scene graphs and bindings | 1.0, for JavaFX 25 (JDK 23+) |
| **[luvjfx-reactive](https://github.com/luvml/luvjfx-reactive)** | Validated, dependent form values for luvjfx | not released |
| **luvasm** | x86-64 machine code, checked by javac and a memory-safety verifier | experimental, not public yet |
| **[luvx-base](https://github.com/luvml/luvx-base)** | The fragment types luvml is built on, for a DSL or renderer of your own | 2.7, active |
| **[luvx-char_sequence](https://github.com/luvml/luvx-char_sequence)** | Enum constants that are text | 2.5 |
| **[gen](https://github.com/luvml/gen)** | Generates luvml's element and attribute functions | a maintainer's tool |
| **[luvjfx-gen](https://github.com/luvml/luvjfx-gen)** | Generates luvjfx from the JavaFX API | a maintainer's tool |
| **[examples](https://github.com/luvml/examples)** | Small programs with luvml and luvs | source to read |
| **[luvx-examples](https://github.com/luvml/luvx-examples)** | A miniature DSL built on luvx-base | source to read, dated |

`luvml_1_1` and `luvml_1_3` are the archived 1.x line.

## How they depend on one another

```
luvx-char_sequence
├── luvs
└── luvx-base
    ├── luvml
    │   ├── luvtea          + TeaVM     (luvtea-maven-plugin: its dev loop)
    │   ├── luvue           + Vue.js, in the page
    │   └── luvml-jsoup     + jsoup
    └── luvdocx             + docx4j

luvjfx                      + JavaFX
└── luvjfx-reactive         + int4 FX

luvasm                      nothing but the JDK
```

Maven brings along what a library stands on. luvml and luvs need nothing from outside this organisation.

## For coding agents

The API is meant to be written by guess. [ai-expectations.md](https://github.com/luvml/luvml/blob/main/ai-expectations.md) lists the places where a guess still goes wrong, and the two tutorials ([luvml](https://github.com/luvml/luvml/blob/main/luvml_tutorial.md), [luvs](https://github.com/luvml/luvs/blob/main/luvs_tutorial.md)) are short enough to read whole. How often a small model gets it right is measured, in the `ai-bias/` folder of both repositories.

## License

Apache License 2.0 — see [LICENSE](https://github.com/luvml/.github/blob/main/LICENSE). Each repository listed above carries its own copy.
