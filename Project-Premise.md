> **Status:** Draft for discussion. Updated 2026-12-19.
> The markup and styles below illustrate the idea. There is no runnable framework yet.

# Project premise

**What if changing the layout of a native application were as simple as editing a stylesheet?**

With NativeCascade, you would describe the controls in HTML, style them in CSS and connect them to your application code. At build time, a compiler would turn the markup and styles into code and data for each supported operating system. The application could open a window and draw the interface without loading a browser engine or parsing the original files at startup.

## Move a progress bar

Imagine a download manager. Each transfer shows a filename, a progress bar and a Pause button. The HTML tells the compiler which element reports progress and which one accepts input.

```html
<div class="transfers">
  <div class="transfer">
    <span>Summer photos.zip</span>
    <progress aria-label="Summer photos.zip progress" value="64" max="100"></progress>
    <button aria-label="Pause Summer photos.zip">Pause</button>
  </div>
</div>
```

The first layout places all three elements in a row. The progress bar stretches to fill the space between the filename and the button.

```css
.transfer {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 12px;
}

.transfer progress {
  width: 100%;
  accent-color: teal;
}
```

In a narrow panel, the bar might shrink until it becomes hard to read. A designer could make the surrounding panel a query container and add two rules, inside a container query, to give the bar the full width of a second row when that panel is narrow.

```css
.transfers {
  container-type: inline-size;
}

@container (max-width: 480px) {
  .transfer { grid-template-columns: 1fr auto; }
  .transfer progress { grid-area: 2 / 1 / 3 / -1; }
}
```

The container query keeps the narrow rules from overriding the row layout at every size. The width is an illustration, not a chosen breakpoint.

Both layouts would use the same application code to count incoming bytes and pause the transfer. How developers connect that code to the controls is still open.

## What the compiler can do in advance

The compiler could identify the controls, match static selectors, resolve the teal accent color and generate native code and data for the layout. It could also flag an unsupported CSS property at the line where the designer wrote it.

The compiler knows that the bar should fill its row. The running application knows how wide the row is.

| When something changes | Work the native application could do |
| --- | --- |
| Progress moves from 64% to 65% | Update the fill and accessible value. If the bar keeps its size, reuse the surrounding layout. |
| The window narrows | Measure the available space and reposition affected controls. A wrapping filename could move the rows below it. |
| The user presses Pause | Route keyboard or pointer input to the application and reflect the resulting transfer state in the control. |

In a list of hundreds of transfers, a single progress update could leave every other row untouched. That depends on the runtime tracking which values affect each row.

## Where Rust fits

Rust was the starting point for this idea. One possible compiler could generate Rust functions to build the controls, plus data describing their styles. A Rust application could then supply the progress value and handle the Pause action.

The same HTML and CSS could also be useful to teams working in other languages. Keeping the structure, style rules and events separate from the choice of output language would let us explore other targets. Each would need a way to connect application state and callbacks to the compiled interface.

## What native means here

The goal is to share interface sources across operating systems. Each target would still need a compatible build and integration with its window system, fonts, input methods and accessibility services. A native executable alone says little about how a control feels to use. Someone navigating by keyboard should be able to find and activate Pause, and someone using a screen reader should be able to tell which transfer it controls.

The initial focus is application interfaces. The project has yet to choose a rendering library, a first set of platforms or how much of HTML and CSS to support.

## How we would judge the idea

Try the same design change in a small transfer window and in a long list of active downloads. Can a designer rearrange the controls without editing the application logic? Can a user still pause a transfer while the window is resizing? Measure how much layout and drawing each update triggers, input response time and memory use on each target. Those measurements would tell us where compilation helps and where the runtime still needs work.

## Related pages

- [Open questions](Open-Questions) tracks the choices behind this example.
- [Domains](Domains) links to the project records.

## Sources

- Project concept discussion, December 19, 2026.
