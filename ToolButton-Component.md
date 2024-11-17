# ToolButton Component Documentation

The `ToolButton` component is a reusable, accessible button component built with React Aria that provides a consistent look and feel across our application while ensuring proper accessibility features.

## Features

- 🎨 Consistent styling with DaisyUI
- ♿️ Built-in accessibility features
- 🔍 Integrated tooltips with keyboard shortcuts
- 🎯 Active state management
- 💫 Press and hover animations
- 📱 Responsive design

## Usage

### Basic Example

```tsx
import ToolButton from '../common/ToolButton';
import { RiPencilLine } from 'react-icons/ri';

const MyTool = () => {
  return (
    <ToolButton
      label="Draw"
      icon={RiPencilLine}
      onPress={() => console.log('Button pressed')}
    />
  );
};
```

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `label` | `string` | Required | The accessible name and tooltip text |
| `icon` | `IconType` | Required | React Icons component to display |
| `onPress` | `() => void` | - | Function called when button is pressed |
| `toolId` | `string` | - | ID for TLDraw tool selection |
| `editor` | `Editor` | - | TLDraw editor instance |
| `shortcut` | `string` | - | Keyboard shortcut to display in tooltip |
| `tooltipPosition` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'bottom'` | Tooltip placement |
| `isActive` | `boolean` | `false` | Force active state |
| `variant` | `'primary' \| 'secondary' \| 'ghost'` | `'ghost'` | Button style variant |
| `size` | `'sm' \| 'md' \| 'lg'` | `'sm'` | Button size |

## Examples

### Basic Tool Button
```tsx
<ToolButton
  label="Draw"
  icon={RiPencilLine}
  onPress={() => console.log('Drawing')}
/>
```

### Tool Button with Keyboard Shortcut
```tsx
<ToolButton
  label="Select"
  icon={RiCursorLine}
  shortcut="V"
  tooltipPosition="bottom"
  onPress={() => console.log('Select tool')}
/>
```

### TLDraw Integration
```tsx
<ToolButton
  editor={editor}
  toolId="select"
  label="Select"
  icon={RiCursorLine}
  shortcut="V"
/>
```

### Active State Button
```tsx
<ToolButton
  label="Dark Mode"
  icon={RiMoonLine}
  isActive={isDarkMode}
  onPress={toggleDarkMode}
/>
```

## Accessibility Features

The ToolButton component leverages React Aria to provide several accessibility benefits:

1. **Proper ARIA Attributes**
   - Automatically sets `aria-label`
   - Manages `aria-pressed` for toggle states
   - Provides proper role semantics

2. **Keyboard Navigation**
   - Full keyboard support
   - Focus management
   - Space/Enter key activation

3. **Screen Reader Support**
   - Announces button state
   - Provides descriptive labels
   - Includes keyboard shortcut information

## Styling

The component uses DaisyUI classes for consistent styling:

```tsx
<Button
  className={`
    relative btn btn-${size}
    ${isActive ? 'btn-primary' : `btn-${variant}`}
    flex items-center justify-center
    min-h-12 h-12 w-12
    p-2
  `}
>
```

## Best Practices

1. **Always Provide Clear Labels**
   ```tsx
   // Good
   <ToolButton label="Draw Shape" icon={RiShapeLine} />
   
   // Avoid
   <ToolButton label="btn1" icon={RiShapeLine} />
   ```

2. **Use Meaningful Shortcuts**
   ```tsx
   // Good
   <ToolButton label="Select" shortcut="V" icon={RiCursorLine} />
   
   // Avoid complex combinations
   <ToolButton label="Select" shortcut="Ctrl+Shift+Alt+S" icon={RiCursorLine} />
   ```

3. **Consistent Icon Usage**
   ```tsx
   // Use React Icons (ri) consistently
   import { RiPencilLine } from 'react-icons/ri';
   ```

## Why React Aria?

React Aria provides several benefits for our ToolButton component:

1. **Cross-Browser Compatibility**
   - Consistent behavior across different browsers
   - Handles edge cases automatically

2. **Accessibility**
   - ARIA attribute management
   - Keyboard interaction patterns
   - Screen reader announcements

3. **State Management**
   - Handles pressed states
   - Manages focus states
   - Provides hover state utilities

4. **Developer Experience**
   - Type-safe props
   - Consistent API
   - Reduced boilerplate

## Related Components

- `DrawingTools` - Collection of drawing-related tool buttons
- `ThemeController` - Theme toggle using ToolButton
- `ModeToggle` - Focus/Flex mode toggle using ToolButton

## Understanding the Basics

The ToolButton component is built with React and TypeScript, but its core concept is based on regular JavaScript and HTML. Here's how it looks in both versions:

### 1. Basic HTML/JavaScript Version
```html
<div class="tooltip" data-tip="Draw Tool">
  <button 
    type="button"
    class="tool-button"
    aria-label="Draw"
  >
    <svg><!-- icon here --></svg>
  </button>
</div>

<script>
const toolButton = {
  init(label, icon, onClick) {
    const button = document.querySelector('.tool-button');
    button.addEventListener('click', onClick);
  }
};

// Using it
toolButton.init('Draw', 'pencil-icon', () => {
  console.log('Drawing!');
});
</script>
```

### 2. Same Component in React TypeScript
```tsx
import { RiPencilLine } from 'react-icons/ri';

<ToolButton
  label="Draw"
  icon={RiPencilLine}
  onPress={() => console.log('Drawing!')}
/>
```

## Key Takeaways

1. **It's Just HTML and JavaScript**: 
   - React components are just fancy ways to write HTML and JavaScript
   - The ToolButton is essentially a `<button>` with extra features

2. **Event Handling**:
   ```javascript
   // JavaScript
   button.addEventListener('click', handleClick);

   // React
   <ToolButton onPress={handleClick} />
   ```

3. **Props are Like Function Parameters**:
   ```javascript
   // JavaScript
   function createButton(label, icon, onClick) {
     // create button
   }

   // React
   interface ToolButtonProps {
     label: string;
     icon: IconType;
     onPress: () => void;
   }
   ```

## Common Use Cases

### JavaScript Way
```javascript
const drawButton = {
  isActive: false,
  toggle() {
    this.isActive = !this.isActive;
    document.querySelector('.tool-button').classList.toggle('active');
  }
};
```

### React Way
```tsx
const DrawTool = () => {
  const [isActive, setIsActive] = useState(false);
  
  return (
    <ToolButton
      label="Draw"
      icon={RiPencilLine}
      isActive={isActive}
      onPress={() => setIsActive(!isActive)}
    />
  );
};
```

## Remember
- If you understand how to make a button in JavaScript, you can use ToolButton in React
- The component just adds TypeScript types and React features on top of basic JavaScript
- You can always start with JavaScript and convert to TypeScript React later

## Questions?

For additional support or questions about implementing the ToolButton component, please reach out to the development team or refer to the React Aria documentation.
```

This documentation provides a comprehensive guide that:
- Explains the component's purpose and features
- Shows various usage examples
- Details the available props
- Highlights accessibility features
- Provides best practices
- Explains the benefits of React Aria
- Includes related components