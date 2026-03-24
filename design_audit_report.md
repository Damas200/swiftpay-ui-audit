# UI/UX Design Audit Report

## SwiftPay – Send Money Screen

---

## Executive Summary

This report presents a comprehensive audit of the SwiftPay “Send Money” screen. The objective was to identify usability, accessibility, and design issues before development, in alignment with the Shift Left approach.

The audit revealed several critical and high-severity issues, particularly related to input clarity, accessibility compliance, and error prevention. These issues pose a risk of user confusion and financial errors, which are especially critical in a fintech context.

Addressing these issues early will significantly improve user experience, reduce development rework, and ensure compliance with usability and accessibility standards.

---

## Audit Scope

* Screen Reviewed: Send Money Screen
* Design Tool: Figma (Read-only prototype)
* Platform Context: Mobile-first fintech application

---

## Audit Methodology

The evaluation was conducted using established UX and accessibility frameworks:

* **Nielsen’s 10 Usability Heuristics**
* **WCAG 2.2 Accessibility Guidelines**
* **Gestalt Principles of Visual Perception**
* **Mobile UX Best Practices (Fintech applications)**

---

## Identified Issues

| ID    | Area                | Issue Description                          | Why It’s an Issue                                                                | Severity     | Recommendation                            |
| ----- | ------------------- | ------------------------------------------ | -------------------------------------------------------------------------------- | ------------ | ----------------------------------------- |
| UI-01 | Amount Input        | Missing currency indicator                 | Violates *Match between system and real world*; users may send incorrect amounts | **Critical** | Add clear currency label (e.g., RWF, USD) |
| UI-02 | CTA Button          | “Send” button disabled without explanation | Violates *Visibility of system status*                                           | **High**     | Provide inline validation or helper text  |
| UI-03 | Color Contrast      | Low contrast text on white background      | Fails WCAG 1.4.3                                                                 | **Critical** | Ensure contrast ratio ≥ 4.5:1             |
| UI-04 | Input Fields        | Placeholder used instead of labels         | Violates *Recognition over recall*                                               | **High**     | Add persistent labels above fields        |
| UI-05 | Error Handling      | No validation or error messages            | Violates *Error prevention*                                                      | **Critical** | Implement real-time validation feedback   |
| UI-06 | Navigation          | Back button small and unclear              | Violates *User control and freedom*                                              | **Medium**   | Increase size and visibility              |
| UI-07 | Layout              | Inconsistent spacing between elements      | Violates *Consistency and standards*                                             | **Medium**   | Apply 8px spacing system                  |
| UI-08 | Recipient Selection | No confirmation of selected recipient      | Violates *Feedback principle*                                                    | **High**     | Display recipient name and avatar clearly |
| UI-09 | Touch Targets       | Buttons too small for mobile interaction   | Fails WCAG 2.5.5                                                                 | **High**     | Ensure minimum size of 44x44px            |
| UI-10 | Visual Hierarchy    | Amount field not visually emphasized       | Violates *Hierarchy principle*                                                   | **Medium**   | Increase size, contrast, and spacing      |

---

## Positive Aspects

* Clean and modern interface design
* Logical flow (recipient → amount → send)
* Minimalistic layout reduces cognitive load
* Familiar fintech interaction patterns

---

## Overall Recommendations

* Prioritize accessibility compliance (WCAG 2.2)
* Improve form clarity and validation feedback
* Establish a consistent design system (spacing, typography)
* Strengthen visual hierarchy for critical actions
* Enhance affordance of interactive elements

---

## Conclusion

The SwiftPay “Send Money” screen provides a solid visual foundation but requires improvements in usability and accessibility. Addressing these issues at the design stage will reduce development costs, prevent user errors, and ensure a secure and intuitive financial experience.
