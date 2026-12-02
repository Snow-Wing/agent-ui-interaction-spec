# AI Agent UI Interaction Design Language

> Version v3.5 | 2026-12-02 | Author: Snow Wing  
> Purpose: to give the UI and interaction problems of AI-built software a vocabulary that can be read, written, and placed directly onto the design file.  
> Summary: **this is not a programming language. It is a naming convention that lets AI and humans agree on "what the interface looks like" and "what happens when it is touched".**  
> Note: **this document applies to any software with a graphical interface; any software with a graphical interface can use this design approach.**

---

## 1. What This Document Solves

**The real problem**: when an application is generated with AI, the interface often does not match what was imagined — sometimes it differs enormously.

**Why this happens**: natural language cannot describe a concrete complex graphic precisely, and it is even less able to describe a dynamic UI that carries interaction.

**So what is needed**: an intermediate language sitting between "plain speech" and "the design file". It must satisfy three things at once — a human can write it, an AI can read it, and it can be applied directly to layer names in a design tool.

---

## 2. The Solution: A Six-Step Workflow

| Step                        | What you do                                                                                                                                                                                                           | Output                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| 1 Prepare the prerequisites | One professional UI design tool that supports MCP; one AI agent                                                                                                                                                       | Both roles in place            |
| 2 Connect the MCP           | The agent connects to the design tool's MCP and edits the project file directly                                                                                                                                       | An editable project file       |
| 3 Two designs               | The project file = the **static design** (content in detail); from the static design plus a description of the motion, generate an HTML **dynamic design** (demonstration only, no real functionality; see Section 4) | Static design + dynamic design |
| 4 Write the plan            | From the two designs plus a description of the functionality, generate a **global plan document**: technical route, development framework, concrete features, front-end and back-end implementation logic             | Global plan document           |
| 5 Generate code             | From the designs plus the global plan document, generate the code for real                                                                                                                                            | The program                    |
| 6 Finish and distribute     | Refine, package, distribute                                                                                                                                                                                           | The finished application       |

Three points:

1. **Step 2 determines the nature of the output.** What the agent produces through MCP is **the design tool's project file itself** — layers clearly separated, visually editable by hand — not an image. Everything downstream depends on this.
2. **Step 5 is a double guarantee and a double constraint.** The design governs "what it looks like and how it moves"; the global plan document governs "what it does and how it is implemented". The direction comes from the document, the appearance comes from the design, and each constrains the other.
3. **Measured consistency reaches 96%** (varying with project complexity).

---

## 3. Prerequisites: Three Necessary Conditions

### 3.1 A professional UI design tool

It must **support MCP**. Figma, Pencil, Pixso and similar tools qualify.

The test for whether such a tool is sufficient: its output is a **project file** rather than a bitmap — it has a layer tree (to express hierarchy), containers (to hold child elements), vectors and text, several artboards side by side (to express the multiple states of an interface), and bitmap export (for comparison and verification).

### 3.2 An AI agent

Codex, Claude Code, WorkBuddy, DeepSeek Harness and similar.

Its job is not only to "generate". It must also be able to understand requirements, read and write real files, carry out many steps in a row, and **read back what it changed in order to verify it**. That last one decides whether the output converges or merely "looks about right".

### 3.3 The connection: MCP

Once the agent is connected to the design tool's MCP, it can read the structure, create nodes, change properties and export images — in effect editing the project file by hand.

Three hard requirements:

| Requirement               | Meaning                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Operates on the real file | It changes the project file currently open, not a cloud snapshot or an exported image |
| Readable back             | After a change it can read back node properties, position and visibility              |
| Exportable                | It can export a bitmap for a before-and-after pixel comparison                        |

---

## 4. The Two Designs: Division of Roles

Once the three prerequisites are in place, the first real piece of work is drawing two designs. They are not duplicated effort; the division of labour is fixed.

|                       | Static design                                                         | Dynamic design                                                                 |
| --------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| What it is            | The design tool's project file itself                                 | An HTML page generated from the static design plus a description of the motion |
| What it records       | What exists, what it looks like, how many states it has               | What happens when it is touched, and how it gets there                         |
| Records motion        | No                                                                    | Yes                                                                            |
| Records functionality | No                                                                    | **No** — demonstration and motion preview only                                 |
| Who edits it          | A human can drag layers directly; AI edits through MCP                | AI generates it; a human edits the description                                 |
| Authority             | The single authoritative record; when the two disagree, this one wins | A derivative, regenerable at any time                                          |

### 4.1 Static design (the design tool's project file): the record of material and states

- It answers **static facts**: which Regions make up this screen, which Sets each Region contains, how many states each Set has, and what each state looks like.
- It must be **a project file a human can take over**: clear layers, standard naming, open and edit by double-click. An image cannot do this, which is why the MCP connection of step 2 decides everything downstream.
- It **does not record animation**. A gear turning once, an icon bouncing, text fading in and out — these are not "states". Write them in and the static design stops being a record.

### 4.2 Dynamic design (the HTML file): the bridge between earlier UI design and later code

That is its real position, and it is the more often underestimated of the two.

The static design can only say "this button has `2 Selected` and `3 Cancelled`". It cannot say "selected to cancelled takes 340 ms, the text fades out before the label changes, and the group stays centred throughout". If the coding stage has only the static design, the motion has to be described again out loud — and describing it out loud is exactly where ambiguity creeps back in.

The dynamic design sits precisely in between:

```
Static design     containers + states    led is written into the names, statically readable
     ↓  generated from the static design plus a description of the motion
Dynamic design    leads + transitions    clickable, visible, reproducible
     ↓  handed to development together with the global plan document
The program       real functionality      appearance from the design, feel from the parameters
```

|                                                                                        |              |                                                                                                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Looking left, it turns the static design's naming into something clickable.** Is \`S | Menu (led "F | Main interface Sidebar expanded")\` actually comfortable to use? Does the sidebar push in or float over? Does "Back" really step back one state? One click answers all of it. These questions cannot be checked in the static design, and by the time they show up in the code it is already too late. |

**Looking right, it gives the code a reproducible sample of behaviour.** Transition duration, easing curve, ordering, the timing of state changes — all pinned down inside a file that runs. Implementation copies the parameters instead of each party interpreting "a bit faster" or "a bit softer" for themselves.

So the bridge has three functions:

| Function         | How it shows                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verification** | It turns the static design's naming into a clickable test: a wrong lead, a wrong target, a wrong step all surface on the spot in the demonstration                                    |
| **Transmission** | It pins the motion parameters into a reproducible sample, so "I said a quick fade-in" does not become "you implemented a flash"                                                       |
| **Isolation**    | It carries no real functionality, so changing it costs nothing; a broken demonstration does not mean broken functionality, and the two kinds of problem do not contaminate each other |

### 4.3 Why one design cannot replace the two

A single design carrying both "what it looks like" and "how it moves" produces an unanswerable question: **are these two visual differences two states, or one in-between state of a transition?**

- In the static design they must be **states**, otherwise every extra appearance costs an extra layer and the layer tree soon runs out of control.
- In the dynamic design there must be a **transition**, otherwise a click teleports and the feel cannot be judged.

Once the two are separated, every difference belongs to exactly one place and cannot be misread as the other.

### 4.4 Keeping the two in sync

1. **Change the static design first, then the dynamic design.** Reverse the order and the dynamic design becomes the de facto source file — and it is HTML, which nobody wants to maintain UI structure in.
2. **One-to-one between elements and states**: every element and every state that appears in the dynamic design must be findable in the static design, and every state in the static design must be demonstrable in the dynamic design.
3. **When they disagree, the static design wins.** The dynamic design is a derivative; putting it right means implementing it once more, which is cheap.

---

## 5. The Design Language

This is the most important part of the document. The language has two kinds of word — **nouns** (what things are called) and **verbs** (how things change) — plus a layer of **naming syntax** (how to write them into layer names).


### 5.1 Noun concepts

#### 5.1.1 Element

Everything in a design is called an **Element**.

Element is a **relative concept**: it means "any piece of content in one design". An icon is an Element, a line of text is an Element, a divider is an Element, an entire bottom bar is an Element, and a whole interface is an Element.

#### 5.1.2 Container

**Anything that can hold Elements is a Container**, corresponding to a container in the design tool. A Container holds one or more Elements, and **is itself also an Element**.

Container is the general term for "something that can hold child elements". It is not one specific level.

#### 5.1.3 Layer

A **real layer** in the design tool — one node in the project file's layer tree (Frame, Group, vector, text, and so on).

A Layer is a **physical unit**; Element and Container are **semantic names for those physical units**:

- Every Container necessarily corresponds to one node in the layer tree (a Frame that can hold child elements).
- But not every Layer is a Container: text layers and vector layers cannot hold child elements; they carry content and do not form Containers.
- Whichever kind it is, seen from the level above it is an **Element**.

#### 5.1.4 The three kinds of Container: Set / Region / Frame of interface

A note on wording: in this document **Frame** is short for **Frame of interface** and always means one interface. An animation frame is never called "frame" here; where the text has to refer to one it says "in-between state", so the two can never be confused.

**Set**　A Container holding the several states of one and the same Element. A Set is a Container, and like any Container it can itself be seen as an Element.

> Example: a control such as an icon or a button that has more than one state (pressed / not pressed) can be called a Set.

**Region**　A Container holding several Sets. A Region is a Container, and like any Container it can itself be seen as an Element.

> Example: a bar or a menu — something holding several controls, each with several states — can be called a Region.

**Frame of interface**　One complete interface is called a Frame of interface. It is a Container, and like any Container it can itself be seen as an Element. A Frame of interface may hold several Regions, several Sets and several Elements.

> Example: one complete interface artboard is itself a Frame of interface.

#### 5.1.5 Three comparisons

**Element / Container / Layer**

| Concept       | What it is                                   | In the design tool                                | Can hold child elements | Relative concept                         |
| ------------- | -------------------------------------------- | ------------------------------------------------- | ----------------------- | ---------------------------------------- |
| **Element**   | Any piece of content in a design             | Any layer node                                    | Not necessarily         | Yes (a name relative to the level above) |
| **Container** | Something that holds Elements (general term) | A Frame that can hold child elements              | Yes                     | Yes (a Container is itself an Element)   |
| **Layer**     | A real layer in the design tool              | A layer-tree node (Frame / Group / vector / text) | Depends on type         | No (a physical unit)                     |

**Set / Region / Frame of interface**

| Concept                | Definition                                     | Holds                                             | Typical example | How its states are expressed                                    |
| ---------------------- | ---------------------------------------------- | ------------------------------------------------- | --------------- | --------------------------------------------------------------- |
| **Set**                | Container of the several states of one Element | That Element's appearance in each state           | Button, icon    | State layers stacked inside the Set; all but the default hidden |
| **Region**             | Container holding several Sets                 | Several Sets plus the loose pieces of this Region | A bar, a menu   | A Region itself has no states; no state layers are built        |
| **Frame of interface** | One complete interface                         | Several Regions / Sets / Elements                 | Main interface  | One state per Frame: open a new artboard                        |

#### 5.1.6 Containment and relativity

```
Design (the project file)
└─ Frame of interface: Main interface
   ├─ Region: Top status bar
   ├─ Region: Primary action area
   │  ├─ Set: Start game
   │  │  ├─ State layer 1 Default
   │  │  ├─ State layer 2 Selected
   │  │  └─ State layer 3 Cancelled
   │  └─ Set: Settings
   └─ Region: Bottom bar
      └─ Set: Menu
```

Three consequences follow:

1. **A Container, a Set, a Region and a Frame of interface can all be called an Element** — this is exactly what the relativity and the breadth of "Element" means: the same object is an Element looking up and a Container looking down.
2. **Sets, Regions and Frames of interface are all Containers.** All of them have the Container property of holding several Elements, but each carries a separate restriction (what it holds, how its states are expressed). They are not interchangeable.
3. Talk about an Element in relation to something: "X is an Element of Y" is more precise than "this is an Element".

### 5.2 The verb concept: Lead

#### 5.2.1 Definition

There is only one verb concept: **Lead**.

**A Lead is the expression of every dynamic change and every state change.**

A Lead is **not a reference; it is a lead** — some Container triggers it, and it goes to, or brings into being, something else. It is **directed**.

#### 5.2.2 Who can lead

| Subject                | What it can lead                                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Set**                | Sets, Frames of interface, Regions, any Element; it can lead the several states of a Set; and it can lead itself — taking itself from one of its states to another |
| **Frame of interface** | Frames of interface, Regions; it can lead itself to another state (that is, switch to another Frame)                                                               |

#### 5.2.3 What can be led to

| Target                                | Meaning                                         | Example                                       |
| ------------------------------------- | ----------------------------------------------- | --------------------------------------------- |
| **Frame of interface**                | The whole interface switches                    | Click a button, go to another interface       |
| **Region**                            | A Region appears / expands / collapses          | Expand a menu, slide out a drawer             |
| **Set**                               | Another Set changes state                       | Take "Settings" from default to selected      |
| **A Set's state / a state of itself** | It changes state; the structure does not change | A button goes from "not pressed" to "pressed" |

#### 5.2.4 Three examples

**Example 1: a Set leads a Frame of interface.** A button is clicked and an interface opens — the Set "Button" led the Frame of interface it opened.

**Example 2: a Set leads itself.** A button has selected, pressed and unpressed states; pressing it means the Set "Button" led itself to another state — from "unselected" to "selected".

**Example 3: a Frame of interface leads a Frame of interface (a switch of interface state).** A sidebar opened by a swipe from the main interface is the **Frame of interface** "Main interface" changing state:

| Step                                        | Explanation                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------ |
| How the static design does it               | Open a new Frame and record this state change                                              |
| How the new Frame differs from the original | Compared with the original, one extra **Region**: "Sidebar expanded"                       |
| How the Lead is written                     | The first Frame leads the second; the second, in turn, leads the Region "Sidebar expanded" |
| The reverse direction                       | Swiping back to collapse is the new Frame leading back to the original                     |

**One criterion here is worth remembering**: if the change is triggered by a specific control (clicking a button to expand the menu), write it as "the Set leads a Frame"; if there is no specific control (a swipe gesture, a system event), write it as "a Frame leads a Frame". The two do not contradict each other; only the trigger differs.

#### 5.2.5 Direction carries meaning

A Lead is directed, and the direction itself carries meaning:

| Direction       | Written as       | Meaning                  |
| --------------- | ---------------- | ------------------------ |
| previous → next | `p>>q` or `1>>2` | confirm, advance, expand |
| next → previous | `q>>p` or `2>>1` | return, undo, collapse   |

"Leading from the next state to the previous one" is simply return, is it not? And conversely, "leading from the previous state to the next one" is confirm.


### 5.3 Naming syntax

Naming syntax is written on the container layer names of the **static design** (the design tool's project file). It has three layers: container naming, state order, behaviour suffix.

#### 5.3.1 Container naming

It matches the Container's real name in the design tool:

```
S|Button          Set
R|Menu            Region
F|Main interface  Frame of interface
```

- The prefixes `S` / `R` / `F` stand for Set, Region and Frame of interface.
- The vertical bar is **half-width (ASCII)**, with no space between it and the letter, or between it and the name.
- Loose pieces that have no multiple states and are not Containers (dividers, readouts, background gradients) take no prefix; they use their plain semantic name.
- The name after the prefix may be in any language; the examples here use English.

#### 5.3.2 State order inside a Set

A state layer is named **number + space + state name**, numbering from 1, and **1 is always the default state**:

```
S|Button
    1 Default
    2 Selected
    3 Pressed
```

**Relative states**: `p` is the previous state and `q` the next one. When a Set has many states and numbers are inconvenient, use the relative form:

| Written as | Meaning |
| --- | --- |
| `p>>q` | previous state → next state (advance) |
| `q>>p` | next state → previous state (go back) |

**One Lead moves one step.** A state change always passes through each step in turn — even a direct click necessarily paints the "Selected" appearance first, and only then settles into the following state. So a leap across states does not really exist in a UI, and **`1>>3` is never a valid form**. To go from default to the third state, write two leads:

```
S|Button (led "self" 1>>2; led "self" 2>>3)
```

This has a further advantage: the name tells you how many visual changes will occur, so nobody has to guess whether a skipped number concealed an in-between state.

#### 5.3.3 Behaviour suffix

This is where the "lead" action and the state change are written. It is an action, yet it is **written after the container name**:

```
S|<set name> (led "<target>" <order>)
F|<frame name> (led "<target>" <order>)
```

- `led` means lead.
- `<target>` has three forms: **the target Container's full name** (prefix included) / `self` (itself) / `dcd` (decide — the one currently selected).
- `<order>` is the state order, written `1>>2` or `p>>q`, and it **may move one adjacent step only** (`1>>3` is invalid; see 5.3.2).
- Leading to a Frame of interface or to a Region needs no order (the target is not "which state"); leading to a Set, or to itself, requires one.

#### 5.3.4 Written forms and meanings

```
S|Button (led "F|Main interface")      on click, go to the main interface (Set leads Frame)
S|Button (led "R|Menu")                on click, expand the Region "Menu" (Set leads Region)
S|Button (led "S|Settings" 1>>2)       on click, take the Set "Settings" from default to selected (Set leads Set)
S|Button (led "self" 1>>2)             on click, take itself from default to selected (Set leads itself)
S|Button (led "self" 2>>1)             clicked again, itself returns to default
S|Back (led "dcd" q>>p)                Back: take the currently selected Set from its next state back to its previous one
F|Main interface (led "F|Main interface Sidebar expanded")
                                       swipe to expand: Frame leads Frame (a gesture, no specific control)
F|Main interface Sidebar expanded (led "F|Main interface")
                                       swipe back to collapse: the reverse lead
```

When the target has to be named explicitly, `dcd` can be written together with a named target:

```
S|Back (led "dcd S|Start game" q>>p)   explicit: select "Start game" first, then step it back one state
```

When one Container carries several leads, write them in the same pair of brackets, separated by semicolons:

```
S|Menu (led "self" 1>>2; led "F|Main interface Sidebar expanded")
```

#### 5.3.5 Three reminders

1. **This is not code.** It is not a programming language and not pseudocode. It is only container naming inside the static design (the project file) — naming used to express an Element's leads and thereby fix the interaction logic.
|  |  |
| --- | --- |
2. **Use half-width symbols.** `|`, `>>` and `;` must all be half-width (ASCII); the full-width look-alikes produced by a CJK input method are a different character inside a layer name.
3. **A state name states a state** (Default / Selected / Pressed / Back). Do not write actions or effects into it.

---

## 6. Why This Language Works

Natural language describing an interface carries three ambiguities it cannot avoid, and this language supplies exactly one answer to each:

| Ambiguity | Example | Removed by |
| --- | --- | --- |
| **Structural ambiguity** | "add a menu to the bottom bar" — which box is the bottom bar? Is the menu a separate block, or part of a button? | Container (Frame / Region / Set) and the layer hierarchy |
| **State ambiguity** | "the button has a highlight" — a permanent style, a hover, a press, or a selection? | State order (`1 Default` / `2 Selected` / `3 Pressed`) |
| **Behaviour ambiguity** | "clicking the menu expands it" — is the expansion an overlay or a new interface? How does it collapse? | Lead (`led`, written into the container name) |

Say all three clearly and the interface is described. The larger value is that **one piece of writing pays off twice** —

- The static design's layer tree is itself a readable record of interaction: the names alone tell you who leads whom, and to which state.
- The dynamic design and the coding stage implement straight from that naming, without going back to guess "what was wanted at the time".

And because the project file can be exported for comparison, "close enough" does not count as done: either the difference is zero, or there is a list of differences that can be explained.

---

## 7. Closing

The language and concepts above are not a programming language. They exist so that AI and humans can agree on what "the UI design" and "the interaction logic" mean — reducing ambiguity through standardised language.

The final goal is one thing only: **that the program AI produces and the interaction it designs match what the human imagined**, and so yield a more satisfactory, more complete, more usable result.

---

## Appendix A: A Complete Example

Taking "Main interface" and "Sidebar expanded" as the example, the naming on the static design looks roughly like this:

```
F|Main interface (led "F|Main interface Sidebar expanded")
    R|Top status bar
        S|Time (led "self" p>>q)
    R|Primary action area
        S|Start game (led "self" 1>>2; led "self" 2>>3)
        S|Settings   (led "self" 1>>2)
        S|Delete     (led "self" 1>>2)
    R|Bottom bar
        Bar top hairline
        S|Menu (led "self" 1>>2; led "F|Main interface Sidebar expanded")
        S|Back (led "dcd" q>>p)

F|Main interface Sidebar expanded (led "F|Main interface")
    R|Sidebar
        S|New
        S|Open
    (everything else identical to the original Frame)
```

How to read it:

- The first line says that the Frame "Main interface", by swipe, leads to the Frame "Sidebar expanded".
|  |  |
| --- | --- |
- `S|Menu` carries two leads at once: press feedback (it leads itself) and expanding the menu (it leads a Frame).
- Everything else in the new Frame is **kept as it is**; the only addition is the Region `R|Sidebar` — which is exactly how "a state change of a Frame of interface" is written.
- The lead on the first line of the new Frame is the reverse, collapsing action.
