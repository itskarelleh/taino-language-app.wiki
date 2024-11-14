# Styling Guide

## Overview
This guide explains the styling patterns and best practices used in the React Native + Expo app.

## Table of Contents
1. StyleSheet Basics
2. Common Patterns
3. Constants and Theme
4. Text Styles
5. Layout Patterns
6. Best Practices

## 1. StyleSheet Basics

All styles should be created using React Native's StyleSheet.create():

```typescript
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 8,
    backgroundColor: Colors.background,
  }
});
```

Reference from index.tsx:

```55:122:react-frontend/app/index.tsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    gap: 64,
    backgroundColor: Colors.background,

    padding: 16,
  },
  imageContainer: {
    paddingBottom: 20,
    alignItems: "center",
  },
  image: {
    width: 128,
    height: 128,
  },
  welcomeTextWrapper: {
    alignItems: "center",
    marginBottom: 20,
  },
  welcomeText: {
    fontSize: 24,
    fontWeight: "600",
    textAlign: "center",
  },
  promptText: {
    fontSize: 14,
    marginBottom: 8,
    textAlign: "left",
    alignSelf: "flex-start",
    color: Colors.onSurface.highEmphasis,
    lineHeight: 16.95,
  },
  buttonContainer: {
    marginBottom: 32,
  },
  signUpButton: {
    backgroundColor: Colors.primary,
    borderRadius: 8,
    paddingVertical: 16,

    marginVertical: 10,
  },
  signUpButtonText: {
    color: Colors.background,
    fontWeight: "600",
    textAlign: "center",
    fontSize: 16,
    lineHeight: 19.36,
  },
  continueButton: {
    backgroundColor: Colors.background,
    borderWidth: 1,
    borderColor: Colors.onBackground.highEmphasis,
    borderRadius: 8,
    paddingVertical: 12,
    paddingHorizontal: 32,
  },
  continueButtonText: {
    color: Colors.onBackground.highEmphasis,
    fontWeight: "600",
    textAlign: "center",
    fontSize: 16,
    fontFamily: "Inter",
    lineHeight: 19.36,
  },
});
```


## 2. Common Patterns

### Container Pattern
Most screens follow this basic container pattern:
```typescript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: Colors.background,
    padding: 8,
  }
});
```

### Text Wrapper Pattern
For text sections:

```124:133:react-frontend/app/onboarding/introduction.tsx
  welcomeTextWrapper: {
    flexDirection: 'column',
    width: 'auto',
    paddingHorizontal: 16,
    paddingVertical: 0,
    alignItems: 'center',
    gap: 0,
    flex: 1,
    alignSelf: 'stretch',
  },
```


### Button Styles
Standard button styling:

```92:105:react-frontend/app/index.tsx
  signUpButton: {
    backgroundColor: Colors.primary,
    borderRadius: 8,
    paddingVertical: 16,

    marginVertical: 10,
  },
  signUpButtonText: {
    color: Colors.background,
    fontWeight: "600",
    textAlign: "center",
    fontSize: 16,
    lineHeight: 19.36,
  },
```


## 3. Constants and Theme

### Colors
Use the Colors constant for consistent theming:

```1:52:react-frontend/constants/TextStyles.tsx
export default {
    heading1: {
        color: 'black',
        fontSize: 32,
        fontFamily: 'Inter',
        fontWeight: '700',
        wordWrap: 'break-word'
    },
    heading2: {
        color: 'black',
        fontSize: 24,
        fontFamily: 'Inter',
        fontWeight: '700',
        wordWrap: 'break-word'
    },
    button1: {
        fontSize: 20,
        fontFamily: 'Inter',
        fontWeight: '600',
        wordWrap: 'break-word'
    },
    button2: {
        color: 'black',
        fontSize: 16,
        fontFamily: 'Inter',
        fontWeight: '600',
        wordWrap: 'break-word'
    },
    body: {
        color: 'black',
        fontSize: 16,
        fontFamily: 'Inter',
        fontWeight: '400',
        lineHeight: 28,
        wordWrap: 'break-word'
    },
    caption: {
        color: 'black',
        fontSize: 14,
        fontFamily: 'Inter',
        fontWeight: '400',
        wordWrap: 'break-word'
    },   
    button2Underlined: {
        color: 'black',
        fontSize: 16,
        fontFamily: 'Inter',
        fontWeight: '600',
        textDecoration: 'underline',
        wordWrap: 'break-word'
    }
}
```


### Text Styles
Predefined text styles are available in TextStyles constant. Use these for consistent typography:

Example usage:
```typescript
<Text style={TextStyle.heading1}>Title</Text>
<Text style={TextStyle.body}>Regular text</Text>
```

## 4. Layout Patterns

### Flex Layout
The app primarily uses flexbox for layouts:

```16:21:react-frontend/components/onboarding/Welcome.tsx
  container: {
    flex: 1,
    backgroundColor: Colors.primary, 
    alignItems: 'center',
    justifyContent: 'center',
  },
```


### Responsive Design
The app handles different screen sizes using:

```79:111:react-frontend/app/_layout.tsx
  const isLargeScreen = width >= 768; // Threshold for tablet/desktop

  const aspectRatio = 390 / 844;
  
  let frameHeight = height;
  let frameWidth = frameHeight * aspectRatio;

  if (frameWidth > width) {
    frameWidth = width;
    frameHeight = frameWidth / aspectRatio;
  }

  const scaleFactor = frameHeight / 844;

  const containerStyle = isLargeScreen
    ? styles.largeScreenContainer
    : styles.smallScreenContainer;

  const phoneFrameStyle = isLargeScreen
    ? {
        ...styles.phoneFrame,
        width: frameWidth,
        height: frameHeight,
      }
    : styles.fullScreenFrame;

  const contentStyle = isLargeScreen
    ? {
        transform: [{ scale: scaleFactor }],
        width: 390,
        height: 844,
      }
    : { flex: 1 };
```


## 5. Best Practices

1. **Use Constants**: Always use Colors and TextStyles constants instead of hard-coded values

2. **Consistent Naming**: Follow these patterns:
   - Container: `xxxContainer`
   - Wrapper: `xxxWrapper`
   - Text: `xxxText`

3. **Component Organization**: Keep styles at the bottom of the file:

```41:112:react-frontend/app/onboarding/create-account.tsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 8,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: Colors.onPrimary.highEmphasis,
  },
  backButton: {
    position: 'absolute',
    top: 40,
    left: 20,
  },
  backIcon: {
    width: 24,
    height: 24,
  },
  icon: {
    width: 60,
    height: 60,
    marginBottom: 20,
  },
  welcomeText: {
    fontSize: 30,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  subText: {
    fontSize: 16,
    color: Colors.onSurface.mediumEmphasis,
    marginBottom: 20,
  },
  createAccountButton: {
    backgroundColor: Colors.primary,
    padding: 15,
    borderRadius: 5,
    marginBottom: 15,
    width: '80%',
    alignItems: 'center',
  },
  createAccountButtonText: {
    color: Colors.onPrimary.highEmphasis,
    fontSize: 16,
    fontWeight: 'bold',
    textAlign: 'center',
  },
  orText: {
    fontSize: 16,
    color: '#888',
    marginBottom: 15,
  },
  googleButton: {
    backgroundColor: Colors.surface,
    padding: 15,
    borderRadius: 5,
    marginBottom: 10,
    width: '80%',
    alignItems: 'center',
  },
  appleButton: {
    backgroundColor: Colors.surface,
    padding: 15,
    borderRadius: 5,
    width: '80%',
    alignItems: 'center',
  },
  thirdPartyButtonText: {
    color: '#000',
    fontSize: 16,
    fontWeight: 'bold',
  },
});
```


4. **Avoid Inline Styles**: Use StyleSheet.create() instead of inline styles

5. **Responsive Units**: Use relative units and flex instead of fixed dimensions when possible

6. **Comments**: Add comments for complex style calculations or layouts

7. **Style Inheritance**: Avoid deep style nesting, prefer flat style objects

## Common Style Properties

### Containers
```typescript
container: {
  flex: 1,
  justifyContent: 'center',
  alignItems: 'center',
  padding: 8,
}
```

### Text
```typescript
text: {
  fontFamily: 'Inter',
  fontSize: 16,
  fontWeight: '400',
  lineHeight: 28,
}
```

### Buttons
```typescript
button: {
  padding: 16,
  borderRadius: 8,
  alignItems: 'center',
  justifyContent: 'center',
}
```

For more detailed examples, refer to the component files in the codebase.