# Calculator Specification

## Concept & Vision

A sleek, modern calculator inspired by the iOS calculator aesthetic with smooth animations and intuitive interactions. It delivers a premium feel with responsive haptic-like feedback through subtle animations, making basic math operations a satisfying experience.

## Design Language

**Aesthetic Direction**: iOS-inspired minimal calculator with soft shadows, rounded corners, and a sophisticated dark theme.

**Color Palette**:
- Background: `#1C1C1E` (deep charcoal)
- Display background: `#000000`
- Button number: `#333333` (dark gray)
- Button operator: `#FF9F0A` (orange)
- Button function: `#A5A5A5` (light gray)
- Text: `#FFFFFF` (white)

**Typography**:
- Display: SF Pro Display (system-ui fallback), 64px, right-aligned
- Buttons: SF Pro Text (system-ui fallback), 24px, center-aligned

**Spatial System**:
- Calculator width: 320px
- Button grid: 4 columns, equal sizing
- Button size: 80px × 80px with 12px gaps
- Border radius: 50% for number buttons, 50% for operators

**Motion Philosophy**:
- Button press: scale(0.95) on active, 100ms ease-out
- Result display: subtle fade-in, 200ms
- Smooth transitions on all state changes

## Layout & Structure

**Single Page Structure**:
```
┌─────────────────────────────┐
│      Calculator Display     │
│         (result: 0)         │
├─────────────────────────────┤
│  AC   ±    %     ÷          │
│   7    8    9     ×         │
│   4    5    6     −         │
│   1    2    3     +         │
│   0         .     =          │
└─────────────────────────────┘
```

**Responsive Strategy**: Centered on page, scales down on smaller screens

## Features & Interactions

**Core Features**:
- Basic operations: addition, subtraction, multiplication, division
- Percentage calculation
- Sign toggle (±)
- Clear all (AC)
- Decimal point support
- Chained calculations
- Keyboard support

**Interaction Details**:
- Click/tap: triggers press animation, updates display
- Keyboard: number keys, operators, Enter, Escape, Backspace
- Division by zero: displays "Error"
- Overflow: displays "Error" for very large numbers

**Edge Cases**:
- Multiple decimal points: ignored
- Multiple operators: replaces previous operator
- Leading zeros: prevented
- Empty display on operators: ignored

## Component Inventory

**Display Component**:
- Shows current input or result
- States: normal, error (red text), result (larger font briefly)

**Number Buttons (0-9, .)**:
- Default: dark gray background
- Hover: slightly lighter
- Active: scale down + brightness

**Operator Buttons (+, −, ×, ÷, =)**:
- Default: orange background
- Hover: slightly lighter orange
- Active: scale down + brightness
- Selected state: white background (for last operator)

**Function Buttons (AC, ±, %)**:
- Default: light gray background
- Hover: slightly brighter
- Active: scale down + brightness

## Technical Approach

- Single HTML file with embedded CSS and JavaScript
- No external dependencies
- Pure vanilla JavaScript
- CSS Grid for button layout
- CSS custom properties for theming
- Event delegation for button handling
