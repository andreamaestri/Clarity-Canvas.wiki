## Common Tool IDs
These are the standard tool IDs used in TLDraw that you can use with the ToolButton component:

```tsx
// Basic Tools
<ToolButton
  editor={editor}
  toolId="select"         // Selection tool
  icon={RiCursorLine}
  label="Select"
/>

<ToolButton
  editor={editor}
  toolId="hand"           // Hand (pan) tool
  icon={RiHandLine}
  label="Hand"
/>

// Drawing Tools
<ToolButton
  editor={editor}
  toolId="draw"           // Freehand drawing
  icon={RiPencilLine}
  label="Draw"
/>

<ToolButton
  editor={editor}
  toolId="eraser"         // Eraser tool
  icon={RiEraserLine}
  label="Eraser"
/>

// Shape Tools
<ToolButton
  editor={editor}
  toolId="rectangle"      // Rectangle shape
  icon={RiRectangleLine}
  label="Rectangle"
/>

<ToolButton
  editor={editor}
  toolId="ellipse"        // Ellipse/Circle shape
  icon={RiCircleLine}
  label="Ellipse"
/>

<ToolButton
  editor={editor}
  toolId="line"           // Line tool
  icon={RiLineLine}
  label="Line"
/>

<ToolButton
  editor={editor}
  toolId="arrow"          // Arrow tool
  icon={RiArrowRightLine}
  label="Arrow"
/>

// Text Tools
<ToolButton
  editor={editor}
  toolId="text"           // Text tool
  icon={RiText}
  label="Text"
/>

<ToolButton
  editor={editor}
  toolId="note"           // Sticky note
  icon={RiStickyNoteLine}
  label="Note"
/>
```

## Usage Example
```tsx
import { useEditor } from '@tldraw/tldraw'
import { RiPencilLine } from 'react-icons/ri'

const DrawingTool = () => {
  const editor = useEditor()
  
  return (
    <ToolButton
      editor={editor}
      toolId="draw"
      label="Draw"
      icon={RiPencilLine}
      shortcut="D"
    />
  )
}
```

## Important Notes

1. **Editor Instance Required**
   - Tool selection only works when you provide the editor prop
   - The editor manages the active tool state

2. **Automatic State Management**
   - TLDraw handles the active state when using toolId
   - No need to manually manage isActive prop

3. **Default Shortcuts**
   - V: Select tool
   - H: Hand tool
   - D: Draw tool
   - E: Eraser
   - R: Rectangle
   - O: Ellipse
   - L: Line
   - A: Arrow
   - T: Text
   - N: Note

4. **Active Tool Check**
```tsx
// Check current tool
const isDrawing = editor.getCurrentToolId() === 'draw'
```

Remember that TLDraw will handle the tool state management when you provide both the `editor` and `toolId` props to the ToolButton component.