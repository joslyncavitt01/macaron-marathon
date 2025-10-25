# Suggested Commit Messages

Good commit messages help others (and future you!) understand what changed and why.

## Format
```
Type: Brief description (50 chars or less)

Optional longer explanation if needed.
Can be multiple lines.
```

## Common Types

### Feature (Adding new functionality)
```
feat: Add custom timer duration input
feat: Add Fahrenheit/Celsius temperature toggle
feat: Add print stylesheet for recipes
feat: Add flavor variation suggestions
```

### Fix (Bug fixes)
```
fix: Timer pause button now responds correctly
fix: Progress saving works in Safari
fix: Mobile navigation menu alignment
fix: Checkbox state persists after refresh
```

### Docs (Documentation changes)
```
docs: Update README with troubleshooting section
docs: Add FAQ about macaron techniques
docs: Improve setup instructions clarity
docs: Add video tutorial link
```

### Style (Formatting, design changes)
```
style: Improve mobile responsiveness
style: Update color scheme for better contrast
style: Adjust timer button hover effects
style: Fix recipe card spacing on small screens
```

### Refactor (Code improvements without changing functionality)
```
refactor: Simplify timer initialization logic
refactor: Organize CSS by component
refactor: Clean up JavaScript functions
refactor: Optimize localStorage usage
```

### Performance
```
perf: Reduce page load time
perf: Optimize image sizes
perf: Improve timer accuracy
```

### Test
```
test: Add browser compatibility notes
test: Verify timer functionality across devices
```

### Chore (Maintenance)
```
chore: Update dependencies
chore: Clean up commented code
chore: Update copyright year
```

## Initial Commit

For your first upload:
```
Initial commit - Macaron Marathon v1.0

Complete interactive guide for producing 180 professional macarons
across 3 flavors with built-in timers, progress tracking, and
comprehensive recipes.

Features:
- 7 embedded timers for critical steps
- Quick timer panel with presets
- Progress persistence via localStorage
- Complete shopping list
- Day-by-day breakdown
- 3 sophisticated flavor variations
```

## Example Update Commits

### When you add screenshots:
```
docs: Add screenshots to README

Added 5 screenshots showing:
- Overview page
- Timer functionality
- Batch tracker
- Recipe cards
- Mobile view
```

### When you fix a bug:
```
fix: Resolve timer alert sound on iOS

Audio context now initialized on user interaction
to comply with iOS autoplay policy.

Fixes #1
```

### When you add a new feature:
```
feat: Add temperature unit toggle (°F/°C)

Users can now toggle between Fahrenheit and Celsius
throughout the guide. Preference saved to localStorage.

Closes #5
```

## Tips

1. **Present tense** - "Add feature" not "Added feature"
2. **Imperative mood** - "Fix bug" not "Fixes bug"
3. **Be specific** - "Fix timer pause" not "Fix bug"
4. **Reference issues** - Use "Fixes #123" or "Closes #456"
5. **Keep it short** - First line under 50 characters
6. **Explain why** - Add body text for complex changes

## Bad Examples ❌
```
fixed stuff
Update
asdf
WIP
various changes
```

## Good Examples ✅
```
feat: Add ingredient scaling calculator
fix: Correct pear pâte de fruit quantities
docs: Update contributing guidelines
style: Improve timer button accessibility
refactor: Simplify progress save logic
```

---

**Remember:** Good commit messages help your repository look professional
and make it easier for others to contribute!
