# Ilmversity Wizards Module

A React module providing multi-step wizard components for the Ilmversity portal.

## Structure

```
wizards-module/
├── index.ts                    # Main exports
├── package.json                # Module configuration
├── README.md                  # This file
├── WizardsPage.tsx            # Main routing component
└── components/
    ├── Horizontal.tsx         # Horizontal wizard layout
    ├── Vertical.tsx           # Vertical wizard layout
    ├── CreateAccountWizardHelper.ts  # Helper functions
    └── steps/
        ├── Step1.tsx          # Wizard step 1
        ├── Step2.tsx          # Wizard step 2
        ├── Step3.tsx          # Wizard step 3
        ├── Step4.tsx          # Wizard step 4
        └── Step5.tsx          # Wizard step 5
```

## Usage

### Import in main application:
```typescript
import WizardsPage from 'app/modules/wizards'
// or
import {WizardsPage} from 'app/modules/wizards'
```

### Available exports:
- `WizardsPage` - Main routing component for wizard pages
- `Horizontal` - Horizontal wizard layout component
- `Vertical` - Vertical wizard layout component
- `CreateAccountWizardHelper` - Helper functions for account creation
- `Step1` through `Step5` - Individual wizard step components

## Features

- **Multi-step forms**: Horizontal and vertical wizard layouts
- **Form validation**: Using Formik and Yup
- **Responsive design**: Works on all screen sizes
- **Customizable steps**: Easy to modify and extend

## Dependencies

This module depends on:
- React 19.1.0+
- React Router 7.6.0+
- Formik 2.4.6+
- Yup 1.6.1+
- _metronic layout core (for PageLink, PageTitle)

## Development

This module is designed to be used as a Git submodule in the main Ilmversity portal project.

## License

MIT 