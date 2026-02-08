# Backend Debugging Challenge 🐛

Welcome to the Backend Debugging Challenge! This is an e-commerce backend application that has been intentionally broken with various bugs. Your mission is to find and fix all the bugs to get the application running successfully.

## Challenge Overview

This Node.js/Express backend application has **6 intentionally introduced bugs** that prevent it from starting or running correctly. The bugs are categorized by difficulty:

- **3 Easy Bugs** - Syntax errors, typos, and basic mistakes
- **2 Medium Bugs** - Logic errors and configuration issues  
- **1 Hard Bug** - A subtle, challenging bug that requires deep debugging skills

## Setup Instructions

1. Clone this repository
2. Navigate to the backend directory:
   ```bash
   cd backend
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Try to start the server:
   ```bash
   npm start
   ```

5. Debug and fix the bugs!

## Your Mission

1. **Identify all 6 bugs** preventing the application from running
2. **Fix each bug** to restore full functionality
3. **Test the application** to ensure it works correctly
4. **Document your findings** (optional but recommended)

## Expected Functionality

Once all bugs are fixed, the application should:

- Start successfully without crashing
- Respond to `GET /` with API information
- Respond to `GET /products` with a list of all products
- Respond to `GET /products/:id` with a specific product
- Connect to MongoDB (if configured)

## Testing Your Fixes

After fixing the bugs, test these endpoints:

```bash
# API root (should return welcome message)
curl http://localhost:3000/

# Get all products
curl http://localhost:3000/products

# Get specific product
curl http://localhost:3000/products/1
```

All endpoints should return valid JSON responses.

## Hints

- Read error messages carefully - they often point to the exact problem
- Check syntax, spelling, and file paths
- Consider the order of operations in Express middleware
- Think about what happens during successful vs failed operations
- Some bugs are obvious, others are subtle and counterintuitive

## Rules

- You may use any debugging tools or techniques
- Reading documentation is encouraged
- The bugs cover common real-world issues developers face
- All bugs are fixable with small code changes (no major refactoring needed)

## Difficulty Levels

**Easy Bugs (3):** Should be found quickly with basic error reading skills  
**Medium Bugs (2):** Require understanding of Express.js and REST conventions  
**Hard Bug (1):** Very tricky - looks like one problem but is actually another

## Solution

A complete solution guide is available in `BUGS_DOCUMENTATION.txt` but try to solve it yourself first! The documentation includes:
- Description of each bug
- File paths and line numbers
- Root cause analysis
- Detailed solutions

## Learning Objectives

By completing this challenge, you'll practice:
- Reading and interpreting error messages
- Debugging Node.js applications
- Understanding Express.js middleware
- Database connection handling
- Process lifecycle management
- Attention to detail in code

## Good Luck! 🚀

Remember: Every bug you encounter in this challenge represents something you might see in a real production application. Learning to debug systematically is one of the most valuable skills in software development.

---

**Note:** If you get stuck for more than 30 minutes on any single bug, feel free to check the documentation file for hints. The goal is learning, not frustration!
