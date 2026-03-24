# Accessibility Audit

## SwiftPay – Send Money Screen

---

## Overview

This section evaluates the accessibility of the “Send Money” screen based on **WCAG 2.2 (Web Content Accessibility Guidelines)**.

Accessibility is critical in fintech applications to ensure that all users, including those with visual, motor, or cognitive impairments, can safely and effectively complete financial transactions.

---

## Key Accessibility Issues Identified

### 1. Color Contrast

* **Issue:** Text and UI elements use low-contrast colors (e.g., light gray text on white background)
* **Impact:** Users with visual impairments may struggle to read content
* **WCAG Reference:** 1.4.3 – Contrast (Minimum)
* **Recommendation:** Ensure a minimum contrast ratio of 4.5:1 for normal text

---

### 2. Missing Form Labels

* **Issue:** Input fields rely only on placeholder text instead of visible labels
* **Impact:** Screen readers cannot properly interpret inputs; users may forget field purpose
* **WCAG Reference:** 3.3.2 – Labels or Instructions
* **Recommendation:** Provide persistent labels above all input fields

---

### 3. Touch Target Size

* **Issue:** Buttons and interactive elements are smaller than recommended size
* **Impact:** Difficult for users with motor impairments or on mobile devices
* **WCAG Reference:** 2.5.5 – Target Size
* **Recommendation:** Ensure all touch targets are at least 44x44 pixels

---

### 4. Missing Focus Indicators

* **Issue:** No visible focus state for interactive elements (inputs, buttons)
* **Impact:** Keyboard and assistive technology users cannot track navigation
* **WCAG Reference:** 2.4.7 – Focus Visible
* **Recommendation:** Add clear and consistent focus outlines

---

### 5. Lack of Screen Reader Support

* **Issue:** No indication of semantic structure or ARIA labels
* **Impact:** Screen readers cannot interpret content properly
* **WCAG Reference:** 4.1.2 – Name, Role, Value
* **Recommendation:** Use semantic HTML and appropriate ARIA attributes

---

### 6. Poor Error Identification

* **Issue:** Errors are not clearly communicated or described
* **Impact:** Users may not understand what went wrong
* **WCAG Reference:** 3.3.1 – Error Identification
* **Recommendation:** Provide clear, descriptive error messages near inputs

---

## Summary

The current design does not meet several key WCAG 2.2 requirements and presents significant accessibility barriers.

To ensure inclusivity and compliance, accessibility considerations must be integrated into the design before development begins. Addressing these issues early will improve usability for all users and reduce the risk of exclusion.
