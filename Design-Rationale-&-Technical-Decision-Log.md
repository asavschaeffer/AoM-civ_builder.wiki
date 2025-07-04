# 📄 Design Rationale & Technical Decision Log

## Overview

This document captures the key technical decisions made during development, the rationale behind them, and lessons learned. Each decision includes the context, alternatives considered, and trade-offs accepted.

---

## Frontend Architecture Decisions

### ✅ **Decision: lit-html for Templating**
**Date**: Project inception  
**Status**: Adopted

**Context**: Needed a lightweight, modern templating solution that could handle dynamic UI updates without the overhead of a full framework.

**Alternatives Considered**:
- **React**: Too heavy for our needs, additional build complexity
- **Vue**: Good option but still framework overhead
- **Vanilla DOM manipulation**: Too verbose and error-prone
- **lit-html**: Lightweight, modern, excellent TypeScript support

**Decision**: Chose lit-html for its:
- Minimal bundle size and runtime overhead
- Excellent TypeScript integration
- Tagged template literals feel natural
- Direct DOM manipulation when needed
- No build step required for development

**Trade-offs Accepted**:
- Smaller ecosystem compared to React/Vue
- Manual state management required
- Less tooling and debugging support

**Lessons Learned**:
- lit-html's simplicity is both a blessing and a curse
- Need better patterns for reactive state management
- Template organization becomes critical at scale

---

### ✅ **Decision: CSS Grid + Flexbox Layout System**
**Date**: Early development  
**Status**: Adopted

**Context**: Complex responsive layouts needed for civilization editing interface with multiple grid types (carousel, building grid, units/techs grid).

**Rationale**:
- CSS Grid perfect for 2D layouts (building placement, unit grids)
- Flexbox ideal for 1D flows (carousels, form layouts)
- Avoid layout framework dependencies
- Mobile-first responsive design essential

**Implementation Highlights**:
```css
.units-techs-grid {
  display: grid;
  grid-template-columns: repeat(6, minmax(3rem, 1fr));
  gap: var(--fluid-gap);
}
```

**Results**: Clean, maintainable responsive layouts that work across devices.

---

### ✅ **Decision: CSS Custom Properties for Theming**
**Date**: Early development  
**Status**: Adopted

**Context**: Need consistent visual theming across complex UI with potential for future customization.

**Approach**:
```css
:root {
  --color-background-dark: #120e0b;
  --color-gold-bright: #fde882;
  --fluid-gap: clamp(0.3rem, 0.2rem + 1vw, 1.2rem);
}
```

**Benefits**:
- Consistent design system
- Easy theme modifications
- Responsive sizing with `clamp()`
- No preprocessor dependencies

---

## State Management Decisions

### ⚠️ **Decision: Singleton AppState Pattern**
**Date**: Mid development  
**Status**: Working but needs evolution

**Context**: Needed centralized state management for active entities, UI state, and data references.

**Current Implementation**:
```typescript
class AppState {
  private activeEntityKey: string | null = null;
  private activeActionsKey: string | null = null;
  private activeMajorGodKey: string = "zeus";
  private activeBuilding: string | null = null;
  // ...
}
```

**Problems Identified**:
- Too many separate state properties
- Manual synchronization between state and UI
- localStorage persistence scattered throughout
- Difficult to reason about state changes

**Future Direction**: Migrate to reactive state store with computed properties and subscription system.

---

### 🔄 **Decision: Manual Re-rendering Strategy**
**Date**: Early development  
**Status**: Working but inefficient

**Context**: lit-html requires explicit re-rendering calls.

**Current Approach**:
```typescript
setActive(entityKey: string | null, actionsKey: string | null = null) {
  // Update state
  this.activeEntityKey = entityKey;
  this.activeActionsKey = actionsKey;
  
  // Manual re-render everything
  renderAll();
}
```

**Problems**:
- Re-renders entire application on every state change
- No selective updates
- Performance issues with complex UIs

**Planned Solution**: Reactive subscription system with targeted re-rendering.

---

## Data Architecture Decisions

### ✅ **Decision: TypeScript + Zod for Data Validation**
**Date**: Form system development  
**Status**: Excellent choice

**Context**: Need runtime validation for user-created civilization data with excellent TypeScript integration.

**Implementation**:
```typescript
export const unitSchema = baseEntitySchema.extend({
  type: z.literal('unit'),
  hitpoints: z.number().int().positive(),
  unit_category: z.enum(['human', 'myth', 'hero']),
  // ...
}).superRefine((unit, ctx) => {
  // Custom business logic validation
  if (unit.unit_category === 'myth' && (!unit.abilities || unit.abilities.length === 0)) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      path: ['abilities'],
      message: "Myth units must have at least one ability.",
    });
  }
});
```

**Results**:
- Excellent developer experience
- Runtime safety for user data
- Conditional validation rules
- Clear error messages for users

**Why This Works**:
- Zod schemas serve as both validation and documentation
- TypeScript inference from schemas
- `superRefine` enables complex business rules

---

### ⚠️ **Decision: JSON Structure - Buildings Contain Lists**
**Date**: Initial data modeling  
**Status**: Needs refactoring

**Current Structure**:
```json
{
  "barracks": {
    "functions": {
      "trains_units": ["hoplite", "spearman"],
      "researches_techs": ["bronze_weapons"]
    }
  }
}
```

**Problems Identified**:
- Difficult to query "where is hoplite trained?"
- Hard to copy/fork individual entities
- Relationship management becomes complex
- Poor fit for collaborative editing

**Planned Refactor**: Cross-reference pattern where entities reference each other:
```json
{
  "hoplite": {
    "trained_at": ["barracks", "fortress"],
    "prerequisite_tech": "bronze_weapons"
  }
}
```

**Benefits of New Approach**:
- Self-contained entity definitions
- Bidirectional relationship queries
- Perfect for forking/collaboration
- Wiki-style self-documenting data

---

### 🔄 **Decision: Linear Search Data Access**
**Date**: Early development  
**Status**: Performance bottleneck

**Current Implementation**:
```typescript
// This O(n) operation happens everywhere
const building = Object.values(buildings).find(b => 
  b.name.toLowerCase() === buildingKey
);
```

**Problems**:
- O(n) performance for every lookup
- Repeated traversals of the same data
- Scales poorly with civilization size

**Planned Solution**: Repository pattern with indexed lookups:
```typescript
class EntityRepository {
  private entities = new Map<string, Entity>();
  private byName = new Map<string, string>();
  private byType = new Map<string, Set<string>>();
  
  findByName(name: string): Entity | null {
    const id = this.byName.get(name.toLowerCase());
    return id ? this.entities.get(id) || null : null;
  }
}
```

---

## Form System Decisions

### ✅ **Decision: Schema-Driven Dynamic Forms**
**Date**: Form development  
**Status**: Excellent foundation

**Context**: Need forms that adapt based on user selections (myth units show abilities, ranged units show projectile count).

**Implementation**:
```typescript
.superRefine((unit, ctx) => {
  if (unit.attack?.type === 'ranged') {
    if (unit.attack.range === undefined || unit.attack.range <= 0) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        path: ['attack.range'],
        message: "Ranged units must have a range greater than 0.",
      });
    }
  }
});
```

**Success Factors**:
- Conditional field rendering based on user selections
- Real-time validation with clear error messages
- Excellent UX for complex data structures

**Future Extensions**:
- Support for other entity types (buildings, technologies, gods)
- More sophisticated conditional logic
- Better visual design for complex forms

---

### ✅ **Decision: Morphing Animation System**
**Date**: UX enhancement phase  
**Status**: Impressive but complex

**Context**: Smooth transitions between tile selection and editing create satisfying user experience.

**Implementation**: Transform-based morphing between trigger element and editor form.

**Trade-offs**:
- **Pro**: Excellent user experience, feels magical
- **Con**: Complex animation logic, hard to debug
- **Pro**: Maintains spatial context during editing
- **Con**: Tight coupling between UI elements

**Lesson**: Advanced UX features require proportional complexity in code.

---

## Persistence Decisions

### 🔄 **Decision: localStorage for Persistence**
**Date**: Early development  
**Status**: Temporary solution

**Context**: Need immediate persistence for user edits without backend complexity.

**Current Approach**:
```typescript
localStorage.setItem('customGreekCiv', JSON.stringify(civData));
```

**Limitations**:
- Single-browser persistence only
- No sharing capabilities
- No version control or collaboration
- Storage size limitations

**Future Architecture**: 
- Phase 1: Improved local storage with export/import
- Phase 2: Database backend with user accounts
- Phase 3: Git-like versioning and collaboration

---

## Build & Development Decisions

### ✅ **Decision: Minimal Build Process**
**Date**: Project setup  
**Status**: Appropriate for current scale

**Context**: Prioritize development velocity over build optimization.

**Current Setup**:
- TypeScript compilation only
- No bundling or minification
- Direct ES modules in browser
- CSS served directly

**Benefits**:
- Fast development iteration
- Simple debugging
- No build complexity
- Easy contributor onboarding

**Future Considerations**:
- Bundle optimization for production
- CSS preprocessing if needed
- Asset optimization pipeline

---

## Performance Decisions

### ⚠️ **Decision: Eager Rendering Strategy**
**Date**: Early development  
**Status**: Simple but inefficient

**Current**: Re-render entire application on any state change.

**Problems**:
- Unnecessary DOM updates
- Poor performance with large datasets
- Doesn't scale to complex civilizations

**Planned Solution**: Selective re-rendering with subscription system.

---

## Mobile & Responsive Decisions

### ✅ **Decision: Mobile-First Grid System**
**Date**: Layout development  
**Status**: Working well

**Approach**:
- CSS Grid with overflow scrolling on mobile
- Touch-friendly hit targets
- Modal editing on small screens

**Results**: Good mobile experience without separate mobile app.

---

## Key Lessons Learned

### 1. **Start Simple, Evolve Thoughtfully**
The current architecture works for single-user editing but shows strain points for multi-user collaboration. Starting simple allowed rapid prototyping, but we now have a clear path for architectural evolution.

### 2. **UX Investment Pays Off**
The form system's conditional rendering and morphing animations create genuine delight. Complex UX features require proportional technical investment but dramatically improve user satisfaction.

### 3. **Data Model Drives Everything**
Many current limitations trace back to the initial JSON structure. Getting data relationships right is more important than optimizing code that operates on the wrong data model.

### 4. **TypeScript + Zod Is Powerful**
The combination provides excellent developer experience and runtime safety. The conditional validation capabilities enable sophisticated business rules with clear error messages.

### 5. **Performance Bottlenecks Are Predictable**
Linear searches and full re-rendering are obvious performance issues. The solutions (indexing, reactive updates) are well-established patterns.

---

## Next Architectural Milestones

1. **Cross-Reference Data Model**: Enable wiki-style entity relationships
2. **Repository Pattern**: Replace linear searches with indexed lookups  
3. **Reactive State Management**: Eliminate manual re-rendering
4. **Multi-Civilization Support**: Clean switching between civilizations
5. **Collaboration Infrastructure**: Version control and sharing capabilities

---

*This document is a living record of our architectural evolution. As we implement planned improvements, we'll update this log with results and new decisions.*