# From hacky script to "we could ship this"

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

**Scenario**  
You're continuing your work on the automated product description generator from Labs M1.05 and M1.06. Your code works, but it's messy, monolithic, and fails silently when errors occur. It's time to refactor it using professional development practices: helper functions, modular design, and proper error handling.

**Learning Objectives**
- [ ] Refactor code into helper functions for reusability and testability
- [ ] Modularize functions to separate concerns (validation, API calls, processing)
- [ ] Add comprehensive error handling that shows WHERE errors occur
- [ ] Apply refactoring principles from the morning lesson
- [ ] (Optional - Advanced) Create an API wrapper class with retry logic
- [ ] (Optional - Advanced) Add logging for debugging and monitoring
- [ ] (Optional - Advanced) Refactor code from previous labs using same principles

**Estimated Time:** 120-150 minutes

**Prerequisites:**
- [ ] Completion of Lab M1.05 (API Calling to ChatGPT) OR Lab M1.06 (API Calling with JSON)
- [ ] Understanding of OpenAI API calls
- [ ] Familiarity with Pydantic validation (from M1.06)
- [ ] Basic knowledge of Python functions and error handling
- [ ] Completion of morning lesson: "Automation with Python" (refactoring concepts)

---

## Core path

1. Choose one small script or use the provided starter code.
2. Identify repeated logic and unclear inputs.
3. Extract one helper function.
4. Separate API calls from business logic.
5. Add error handling for one expected failure.
6. Add a focused test and record the result.

> **Work requirement:** The tips provide guidance and partial templates. They do not provide the complete solution. You must write, run, test, and explain your own code.

## Introduction

Welcome to the refactoring lab! This lab builds directly on your work from Labs M1.05 (OpenAI API) and M1.06 (JSON Validation). You've learned how to:
- Call OpenAI API to generate product descriptions (M1.05)
- Validate JSON data using Pydantic (M1.06)

Now it's time to apply professional refactoring skills to make your code:
- **Maintainable:** Easy to understand and modify
- **Testable:** Functions can be tested independently
- **Robust:** Errors are handled properly and show WHERE they occur
- **Reusable:** Helper functions can be used across projects

**Critical Principle:** 
> **DO NOT FAIL SILENTLY - FAIL AND SHOW US WHERE**

When code fails, it must tell you:
- **WHAT** went wrong (error type and message)
- **WHERE** it went wrong (function name, file path, line number)
- **WHY** it went wrong (context and helpful suggestions)

**What you'll build:**
- Refactored product description generator
- Helper functions for common operations
- Modular functions with single responsibilities
- Comprehensive error handling
- (Optional) API wrapper class
- (Optional) Logging system

**Why this matters:**
Refactoring is essential for managing technical debt in AI-assisted development. As you use AI tools to generate code, you must be able to refactor it to professional standards. These skills ensure your code is maintainable, debuggable, and production-ready.

**Success criteria:**
- [ ] Code is refactored into helper functions
- [ ] Code is modular (separate functions for separate concerns)
- [ ] Error handling shows WHERE errors occur (not silent failures)
- [ ] All error types are handled explicitly
- [ ] Code works correctly with provided JSON data
- [ ] (If extras) API wrapper created and logging implemented

---

## Background Story

Your product description generator is working, but you've noticed some problems:

1. **When a file is missing:** The program just stops with no message
2. **When JSON is invalid:** You get a cryptic error or nothing at all
3. **When API calls fail:** The program continues but doesn't tell you what went wrong
4. **When validation fails:** Errors are caught but not shown
5. **The code is hard to modify:** Everything is in one big function

Your manager wants you to refactor the code to be more professional. They say: "If something breaks, I need to know WHERE and WHY, not just that it broke."

You'll refactor the code to:
- Break it into smaller, focused functions
- Add proper error handling that shows location
- Make it easier to test and maintain
- Follow the principles from this morning's lesson

---

## Choose Your Adventure: Two Paths to Refactoring

This lab offers two paths. Choose the one that works best for you:

### Path 1: Refactor Your Own Code
**Best for:** Students who completed M1.05 or M1.06 and want to improve their own code

- Use code from your M1.05 or M1.06 labs
- Analyze your own code for refactoring opportunities
- Apply refactoring skills to code you're already familiar with
- Learn by improving something you built

**Go to:** [Path 1: Refactor Your Own Code](#path-1-refactor-your-own-code)

### Path 2: Refactor Provided Starter Code

**Best for:** Students who want structured guidance or didn't complete previous labs

- Use the provided messy starter code
- Follow step-by-step instructions
- Learn refactoring patterns with guided examples
- See before/after comparisons

**Go to:** [Path 2: Refactor Provided Starter Code](#path-2-refactor-provided-starter-code)

The teacher will provide a repository for you to use in this case.

---

## Path 1: Refactor Your Own Code

### Step 1: Select Your Code

**Objective:** Choose which code to refactor.

**What to do:**
1. Open your code from Lab M1.05 (OpenAI API) or M1.06 (JSON Validation)
2. If you completed both, choose the one that needs more refactoring
3. Make a copy of your code to preserve the original:
   ```python
   # Save as: product_generator_refactored.py
   ```
4. Run your original script before refactoring to confirm baseline behavior:
   ```bash
   python product_generator.py
   ```

**Expected outcome:** You have your code ready to refactor.

**Checkpoint:** Verify you can run your original code successfully.

---

### Step 2: Analyze Your Code

**Objective:** Identify refactoring opportunities in your own code.

**What to do:**
1. Read through your code and identify:
   - **Monolithic functions:** Functions that do too much (load + validate + API + process all together)
   - **Repeated code:** Logic that appears multiple times (could be helper functions)
   - **Silent failures:** Places where errors occur but aren't shown
   - **Mixed concerns:** Validation logic mixed with API calls, or processing mixed with file operations
   - **Hardcoded values:** Strings, numbers, or logic that should be parameters or constants

2. Create a list of issues to fix. Use this template:

   ```markdown
   ## Refactoring Checklist
   
   ### Issues Found:
   - [ ] Function `X` does too much (loads file AND validates AND calls API)
   - [ ] Error handling missing in function `Y`
   - [ ] Code repeated in functions `A` and `B` (could be helper function)
   - [ ] Hardcoded prompt in function `Z`
   - [ ] No error message when file not found
   - [ ] Validation errors caught but not shown
   
   ### Priority:
   1. [Most critical issue]
   2. [Second priority]
   3. [Third priority]
   ```

3. **Questions to ask yourself:**
   - Where does my code fail silently?
   - What logic is repeated that could be a helper function?
   - What functions do multiple things?
   - Where is error handling missing?
   - What would break if I changed one part?

**Expected outcome:** A prioritized list of refactoring tasks.

**Checkpoint:** You have a clear list of what needs to be refactored.

---

### Step 3: Create Helper Functions

**Objective:** Extract reusable logic from your code into helper functions.

**What to do:**
1. Identify repeated patterns in your code. Look for:
   - JSON loading/parsing (appears multiple times?)
   - Data validation (repeated validation logic?)
   - Prompt creation (hardcoded prompts?)
   - Response parsing (same parsing logic in multiple places?)
   - Output formatting (formatting logic repeated?)

2. Create helper functions. Here are examples of what you might create:

   ```python
   # Example helper functions you might create:
   
   def load_json_file(file_path: str) -> dict:
       """Load and parse JSON file."""
       # Your implementation here
       pass
   
   def validate_product_data(product_dict: dict) -> bool:
       """Validate product data using Pydantic."""
       # Your implementation here
       pass
   
   def create_product_prompt(product: dict) -> str:
       """Generate OpenAI prompt for product."""
       # Your implementation here
       pass
   
   def parse_api_response(response: dict) -> dict:
       """Parse OpenAI API response."""
       # Your implementation here
       pass
   
   def format_output(product: dict, description: dict) -> dict:
       """Format final output."""
       # Your implementation here
       pass
   ```

3. Test each helper function independently:
   ```python
   # Test helper functions one at a time
   test_data = {"name": "Test Product", "price": 99.99}
   result = validate_product_data(test_data)
   print(f"Validation result: {result}")
   ```

**Expected outcome:** Helper functions extracted and tested independently.

**Checkpoint:** Each helper function works on its own.

---

### Step 4: Modularize Your Functions

**Objective:** Break large functions into smaller, focused ones.

**What to do:**
1. Identify functions that do multiple things. Look for functions that:
   - Load data AND validate AND process
   - Validate AND call API AND save results
   - Do file operations AND business logic

2. Split them into smaller functions. Each function should have ONE responsibility:

   ```python
   # BEFORE: One function does everything
   def process_products(json_file):
       # Loads JSON
       # Validates data
       # Calls API
       # Processes response
       # Saves results
       pass
   
   # AFTER: Separate functions for each concern
   def load_and_validate_products(json_path: str) -> list:
       """Load JSON and validate products."""
       # Only handles loading and validation
       pass
   
   def generate_description(product: dict, api_client) -> dict:
       """Generate description for one product."""
       # Only handles API call
       pass
   
   def process_products(products: list, api_client) -> list:
       """Process all products."""
       # Only orchestrates the processing
       pass
   
   def save_results(results: list, output_path: str) -> None:
       """Save results to file."""
       # Only handles file output
       pass
   ```

3. Ensure each function has a single responsibility:
   - **Loading function:** Only loads data
   - **Validation function:** Only validates data
   - **API function:** Only calls API
   - **Processing function:** Only processes data
   - **Saving function:** Only saves results

**Expected outcome:** Modular, focused functions where each does one thing.

**Checkpoint:** Each function has a clear, single purpose.

---

### Step 5: Add Error Handling

**Objective:** Add comprehensive error handling that shows WHERE errors occur.

**What to do:**
1. Identify all places where errors could occur:
   - File operations (file not found, permission errors)
   - JSON parsing (invalid JSON format)
   - Data validation (Pydantic validation errors)
   - API calls (network errors, API errors, rate limits)
   - Response processing (missing fields, wrong format)

2. Add try/except blocks with specific error messages. For each error, show:
   - **Function name** where error occurred
   - **Error type** and message
   - **Context** (file path, line number if possible)
   - **Helpful suggestions** (what to check, how to fix)

   ```python
   def load_json_file(file_path: str) -> dict:
       """Load and parse JSON file with error handling."""
       try:
           with open(file_path, 'r') as f:
               data = json.load(f)
           return data
       except FileNotFoundError:
           error_msg = (
               f"ERROR in load_json_file(): FileNotFoundError\n"
               f"  Location: File '{file_path}' not found\n"
               f"  Suggestion: Check that the file path is correct and the file exists"
           )
           print(error_msg)
           raise
       except json.JSONDecodeError as e:
           error_msg = (
               f"ERROR in load_json_file(): JSONDecodeError\n"
               f"  Location: File '{file_path}', line {e.lineno}, column {e.colno}\n"
               f"  Message: {e.msg}\n"
               f"  Suggestion: Check JSON syntax at the indicated location"
           )
           print(error_msg)
           raise
   ```

3. Test with invalid inputs to verify error messages:
   ```python
   # Test error handling
   try:
       load_json_file("nonexistent.json")  # Should show clear error
   except FileNotFoundError:
       pass  # Error message already printed
   ```

**Error message format:**
<details>
<summary>Show code for this step (python)</summary>

```python
f"ERROR in {function_name}(): {error_type}\n"
f"  Location: {context}\n"
f"  Message: {error_message}\n"
f"  Suggestion: {helpful_tip}"
```

</details>

**Expected outcome:** All errors show WHERE they occurred with helpful context.

**Checkpoint:** Test with invalid inputs - all errors show clear messages.

---

### Step 6: Test Your Refactored Code

**Objective:** Verify your refactored code works correctly.

**What to do:**
1. **Test with valid data:**
   - Should work exactly as before
   - Should produce same results

2. **Test with invalid data:**
   - Missing file → Should show file path and suggestion
   - Invalid JSON → Should show line/column of error
   - Invalid product data → Should show which fields are invalid
   - API errors → Should show API error details

3. **Test error scenarios:**
   ```python
   # Test scenarios
   test_cases = [
       ("valid.json", "Should work"),
       ("missing.json", "Should show file not found error"),
       ("invalid.json", "Should show JSON parse error"),
       ("invalid_data.json", "Should show validation errors"),
   ]
   ```

4. **Compare behavior:**
   - Does refactored code work the same as original?
   - Are error messages better?
   - Is code easier to understand?

**Expected outcome:** Refactored code works correctly with better error handling.

**Checkpoint:** All test cases pass with appropriate error messages.

---

### Step 7: Create API Wrapper (Optional - Advanced)

> **Note:** This is a spoiler for tomorrow's class. This step is optional and advanced.

**Objective:** Create a reusable API wrapper class.

**What to do:**
1. Extract OpenAI API calls into a wrapper class:

   ```python
   class OpenAIWrapper:
       """Wrapper for OpenAI API calls with error handling and retry logic."""
       
       def __init__(self, api_key: str, max_retries: int = 3):
           self.api_key = api_key
           self.max_retries = max_retries
           self.client = OpenAI(api_key=api_key)
       
       def generate_description(self, prompt: str) -> dict:
           """Generate description with retry logic."""
           # Your implementation with retry and error handling
           pass
   ```

2. Add retry logic with exponential backoff
3. Standardize error responses
4. Use wrapper in your refactored code

**Expected outcome:** Reusable API wrapper that handles errors and retries.

**Checkpoint:** API wrapper works and handles errors gracefully.

---

### Step 8: Add Logging (Optional - Advanced)

**Objective:** Add logging for debugging and monitoring.

**What to do:**
1. Set up logging configuration:

   ```python
   import logging
   
   logging.basicConfig(
       level=logging.INFO,
       format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
       handlers=[
           logging.FileHandler('product_generator.log'),
           logging.StreamHandler()
       ]
   )
   logger = logging.getLogger(__name__)
   ```

2. Log key operations:
   - File loading (success/failure)
   - Validation results
   - API calls (requests, responses, errors)
   - Processing progress

3. Use logging throughout your code:

   ```python
   logger.info(f"Loading products from {file_path}")
   logger.error(f"Failed to load file: {error}")
   logger.debug(f"API response: {response}")
   ```

**Expected outcome:** Complete audit trail of operations in log file.

**Checkpoint:** Log file contains useful information for debugging.

---

## Path 2: Refactor Provided Starter Code

### Step 1: Analyze the Starter Code

**Objective:** Identify all the issues in the provided starter code.

**What to do:**
1. Read through the starter code below
2. Identify where it fails silently
3. List all the concerns mixed together
4. Note where error handling is missing

**Starter Code:**

<details>
<summary>Show code for this step (python)</summary>

```python
"""
Product Description Generator - STARTER CODE (Needs Refactoring)
This code works but has many issues that need to be fixed.
"""

import json
import os
from openai import OpenAI
from pydantic import BaseModel, Field, validator
from typing import List, Optional

class Product(BaseModel):
    id: str
    name: str
    category: str
    price: float
    features: List[str] = []
    
    @validator('price')
    def price_must_be_positive(cls, v):
        if v <= 0:
            raise ValueError('Price must be positive')
        return v

def generate_product_descriptions(json_file):
    # Load JSON file
    with open(json_file, 'r') as f:
        data = json.load(f)
    
    # Validate products
    products = []
    for item in data.get('products', []):
        try:
            product = Product(**item)
            products.append(product)
        except:
            pass  # Silent failure!
    
    # Generate descriptions
    client = OpenAI(api_key="your-api-key-here")
    results = []
    
    for product in products:
        # Create prompt
        prompt = f"""Create a product description for:
Name: {product.name}
Category: {product.category}
Price: ${product.price}
Features: {', '.join(product.features)}

Generate a compelling product description."""
        
        # Call API
        response = client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        
        # Process response
        description = response.choices[0].message.content
        results.append({
            "product_id": product.id,
            "name": product.name,
            "description": description
        })
    
    # Save results
    with open('results.json', 'w') as f:
        json.dump(results, f, indent=2)
    
    return results

# Usage
if __name__ == "__main__":
    generate_product_descriptions("products.json")
```

</details>

Tip: if you are not using the Field helper from Pydantic, this code will need to be adapted.

**Analysis Questions:**
1. What happens if `products.json` doesn't exist?
2. What happens if JSON is invalid?
3. What happens if product validation fails?
4. What happens if API call fails?
5. What functions do multiple things?
6. Where is code repeated that could be a helper function?

**Expected outcome:** A list of issues to fix.

**Checkpoint:** You've identified at least 5 major issues in the starter code.

---

### Step 2: Create Helper Functions

**Objective:** Extract reusable logic into helper functions.

**What to do:**
1. Create helper functions for common operations:

   ```python
   def load_json_file(file_path: str) -> dict:
       """Load and parse JSON file with error handling."""
       # TODO: Implement with proper error handling
       # Should show WHERE error occurs if file not found or JSON invalid
       pass
   
   def validate_product_data(product_dict: dict) -> Optional[Product]:
       """Validate product data using Pydantic."""
       # TODO: Implement with proper error handling
       # Should show WHICH fields are invalid and WHY
       pass
   
   def create_product_prompt(product: Product) -> str:
       """Generate OpenAI prompt for product."""
       # TODO: Extract prompt creation logic
       pass
   
   def parse_api_response(response) -> str:
       """Parse OpenAI API response."""
       # TODO: Extract response parsing logic
       pass
   
   def format_output(product: Product, description: str) -> dict:
       """Format final output."""
       # TODO: Extract output formatting logic
       pass
   ```

2. Test each helper function independently before using in main code.

**Expected outcome:** Helper functions that can be tested independently.

**Checkpoint:** Each helper function works and handles errors properly.

---

### Step 3: Modularize Functions

**Objective:** Break monolithic function into focused modules.

**What to do:**
1. Split the big function into smaller, focused functions:

   ```python
   def load_and_validate_products(json_path: str) -> List[Product]:
       """Load JSON and validate products."""
       # Uses load_json_file() and validate_product_data()
       # Should show WHERE errors occur
       pass
   
   def generate_description(product: Product, api_client) -> str:
       """Generate description for one product using API."""
       # Uses create_product_prompt() and parse_api_response()
       # Should show WHERE API errors occur
       pass
   
   def process_products(products: List[Product], api_client) -> List[dict]:
       """Process all products and generate descriptions."""
       # Orchestrates the processing
       # Should handle errors for each product
       pass
   
   def save_results(results: List[dict], output_path: str) -> None:
       """Save results to JSON file."""
       # Should show WHERE file errors occur
       pass
   ```

2. Ensure each function has a single responsibility.

**Expected outcome:** Each function has single responsibility.

**Checkpoint:** Main function now just orchestrates, doesn't do the work.

---

### Step 4: Add Error Handling (CRITICAL)

**Objective:** Add comprehensive error handling that shows WHERE errors occur.

**What to do:**
1. **FileNotFoundError:** Show file path and suggest checking file location

   ```python
   def load_json_file(file_path: str) -> dict:
       try:
           with open(file_path, 'r') as f:
               return json.load(f)
       except FileNotFoundError:
           error_msg = (
               f"ERROR in load_json_file(): FileNotFoundError\n"
               f"  Location: File '{file_path}' not found\n"
               f"  Current directory: {os.getcwd()}\n"
               f"  Suggestion: Check that the file path is correct"
           )
           print(error_msg)
           raise
   ```

2. **JSONDecodeError:** Show line number and character position

   ```python
   except json.JSONDecodeError as e:
       error_msg = (
           f"ERROR in load_json_file(): JSONDecodeError\n"
           f"  Location: File '{file_path}', line {e.lineno}, column {e.colno}\n"
           f"  Message: {e.msg}\n"
           f"  Suggestion: Check JSON syntax at line {e.lineno}"
       )
       print(error_msg)
       raise
   ```

3. **Pydantic ValidationError:** Show which fields are invalid and why

   ```python
   from pydantic import ValidationError
   
   def validate_product_data(product_dict: dict) -> Optional[Product]:
       try:
           return Product(**product_dict)
       except ValidationError as e:
           error_msg = (
               f"ERROR in validate_product_data(): ValidationError\n"
               f"  Product ID: {product_dict.get('id', 'unknown')}\n"
               f"  Invalid fields:\n"
           )
           for error in e.errors():
               error_msg += f"    - {error['loc']}: {error['msg']}\n"
           error_msg += f"  Suggestion: Fix the invalid fields above"
           print(error_msg)
           return None
   ```

4. **OpenAI API errors:** Show error type, status code, and message

   ```python
   from openai import APIError
   
   def generate_description(product: Product, api_client) -> str:
       try:
           # API call here
           pass
       except APIError as e:
           error_msg = (
               f"ERROR in generate_description(): APIError\n"
               f"  Product: {product.name} (ID: {product.id})\n"
               f"  Error type: {type(e).__name__}\n"
               f"  Status code: {e.status_code if hasattr(e, 'status_code') else 'N/A'}\n"
               f"  Message: {str(e)}\n"
               f"  Suggestion: Check API key, rate limits, or try again later"
           )
           print(error_msg)
           raise
   ```

5. **Network errors:** Show timeout/connection details

**Error message format:**
<details>
<summary>Show code for this step (python)</summary>

```python
f"ERROR in {function_name}(): {error_type}\n"
f"  Location: {context}\n"
f"  Message: {error_message}\n"
f"  Suggestion: {helpful_tip}"
```

</details>

**Expected outcome:** All errors show WHERE they occurred, not silent failures.

**Checkpoint:** Test with invalid inputs - all errors show clear, helpful messages.

---

### Step 5: Test Your Refactored Code

**Objective:** Verify refactored code handles all scenarios.

**What to do:**
1. **Test with valid JSON file:**
   - Should process products successfully
   - Should generate descriptions
   - Should save results

2. **Test with missing file:**
   ```python
   # Should show: "ERROR in load_json_file(): FileNotFoundError"
   # Should show file path and suggestion
   ```

3. **Test with invalid JSON:**
   ```python
   # Should show: "ERROR in load_json_file(): JSONDecodeError"
   # Should show line number and column
   ```

4. **Test with invalid product data:**
   ```python
   # Should show: "ERROR in validate_product_data(): ValidationError"
   # Should show which fields are invalid
   ```

5. **Test with API errors:**
   ```python
   # Should show: "ERROR in generate_description(): APIError"
   # Should show product name, error type, and suggestion
   ```

**Expected outcome:** All test cases show clear, helpful error messages.

**Checkpoint:** All error scenarios handled with clear messages.

---

### Step 6: Create OpenAI API Wrapper (Optional - Advanced)

**Objective:** Create a reusable API wrapper class.

**What to do:**
1. Create `OpenAIWrapper` class:

   ```python
   import time
   from openai import OpenAI, APIError
   
   class OpenAIWrapper:
       """Wrapper for OpenAI API calls with retry logic and error handling."""
       
       def __init__(self, api_key: str, max_retries: int = 3, timeout: int = 30):
           self.client = OpenAI(api_key=api_key, timeout=timeout)
           self.max_retries = max_retries
       
       def generate_description(self, prompt: str, model: str = "gpt-4") -> str:
           """Generate description with retry logic."""
           for attempt in range(self.max_retries):
               try:
                   response = self.client.chat.completions.create(
                       model=model,
                       messages=[{"role": "user", "content": prompt}]
                   )
                   return response.choices[0].message.content
               except APIError as e:
                   if attempt < self.max_retries - 1:
                       wait_time = 2 ** attempt  # Exponential backoff
                       print(f"API error, retrying in {wait_time} seconds...")
                       time.sleep(wait_time)
                   else:
                       raise
   ```

2. Include retry logic with exponential backoff
3. Standardize error responses
4. Add timeout handling
5. Use wrapper in refactored code

**Expected outcome:** Clean API wrapper that can be reused.

**Checkpoint:** API wrapper handles errors and retries automatically.

---

### Step 7: Add Logging (Optional - Advanced)

**Objective:** Add logging for debugging and monitoring.

**What to do:**
1. Set up logging configuration:

   ```python
   import logging
   from datetime import datetime
   
   logging.basicConfig(
       level=logging.INFO,
       format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
       handlers=[
           logging.FileHandler(f'product_generator_{datetime.now().strftime("%Y%m%d_%H%M%S")}.log'),
           logging.StreamHandler()
       ]
   )
   logger = logging.getLogger(__name__)
   ```

2. Log key operations:
   ```python
   logger.info(f"Loading products from {file_path}")
   logger.info(f"Validated {len(products)} products")
   logger.info(f"Generating description for {product.name}")
   logger.error(f"Failed to generate description: {error}")
   logger.debug(f"API response: {response}")
   ```

3. Log file operations, validation results, API calls, and errors

**Expected outcome:** Complete audit trail of operations.

**Checkpoint:** Log file contains useful debugging information.

---

### Step 8: Refactor Previous Project Code (Optional - Advanced)

**Objective:** Apply refactoring to code from M1.05 or M1.06.

**What to do:**
1. Take code from previous lab (M1.05 or M1.06)
2. Apply same refactoring principles:
   - Create helper functions
   - Modularize code
   - Add error handling
3. Compare before/after

**Expected outcome:** Improved version of previous lab code.

**Checkpoint:** Previous lab code is now more maintainable.

---

## Sample JSON File

Create a file named `products.json` with this structure:

```json
{
  "products": [
    {
      "id": "P001",
      "name": "Wireless Bluetooth Headphones",
      "category": "Electronics",
      "price": 99.99,
      "features": ["Bluetooth 5.0", "Noise Cancelling", "30hr Battery", "Comfortable Fit"]
    },
    {
      "id": "P002",
      "name": "Smart Watch",
      "category": "Wearables",
      "price": 249.99,
      "features": ["Heart Rate Monitor", "GPS", "Water Resistant", "Sleep Tracking"]
    },
    {
      "id": "P003",
      "name": "Laptop Stand",
      "category": "Accessories",
      "price": 49.99,
      "features": ["Adjustable Height", "Aluminum Construction", "Cable Management"]
    }
  ]
}
```

**For testing error handling, also create:**

1. **`invalid_products.json`** - Products with validation errors (negative prices, missing fields)
2. **`malformed.json`** - Invalid JSON syntax
3. Test with missing file (use non-existent filename)

---

## Success Criteria

Before submitting, verify:

- [ ] Code is refactored into helper functions
- [ ] Code is modular (separate functions for separate concerns)
- [ ] Error handling shows WHERE errors occur (not silent failures)
- [ ] All error types are handled explicitly:
  - [ ] FileNotFoundError
  - [ ] JSONDecodeError
  - [ ] Pydantic ValidationError
  - [ ] OpenAI APIError
  - [ ] Network errors
- [ ] Code works with provided JSON data
- [ ] Error messages include:
  - [ ] Function name where error occurred
  - [ ] Error type and message
  - [ ] Location/context
  - [ ] Helpful suggestions
- [ ] (If extras) API wrapper created with retry logic
- [ ] (If extras) Logging implemented and working

---

## Submission Guidelines

Submit one `lab_proof.md` with the code or workflow export, one run or query with its input, the evidence it produced, the final output, and one failure or limitation you hit.

- Make `lab_proof.md` the entry point for the reviewer.
- Keep supporting files next to it and link them from `lab_proof.md`.

## Troubleshooting

**Common issues and solutions:**

**Issue 1: "My code still fails silently"**
- **Solution:** 
  - Make sure you're printing error messages before raising exceptions
  - Check that all try/except blocks include error messages
  - Test with invalid inputs to verify error messages appear

**Issue 2: "Error messages don't show WHERE the error occurred"**
- **Solution:**
  - Include function name in error message
  - Include file path for file operations
  - Include line numbers for JSON errors
  - Use `traceback` module for more detailed location info

**Issue 3: "I don't know what to refactor"**
- **Solution:**
  - Look for functions longer than 20-30 lines
  - Look for repeated code patterns
  - Look for functions that do multiple things
  - Ask: "What would break if I changed this part?"

**Issue 4: "Helper functions are too small"**
- **Solution:**
  - Helper functions should be small and focused
  - It's better to have many small functions than few large ones
  - Small functions are easier to test and reuse

**Issue 5: "Refactoring broke my code"**
- **Solution:**
  - Test each helper function independently
  - Test after each refactoring step
  - Keep original code as backup
  - Use version control (git) to track changes

---

## Additional Resources

**Reference materials:**
- Morning lesson: "Automation with Python" (refactoring concepts)
- [Python Error Handling Best Practices](https://docs.python.org/3/tutorial/errors.html)
- [Pydantic Validation Error Handling](https://docs.pydantic.dev/usage/validators/)
- [OpenAI API Error Handling](https://platform.openai.com/docs/guides/error-codes)

**Tools and software:**
- [Python Debugger (pdb)](https://docs.python.org/3/library/pdb.html)
- [Python Logging](https://docs.python.org/3/library/logging.html)

---

## Learning Reflection

*Optional self-check — not part of the graded submission beyond the single paragraph above.*

After completing this lab, reflect on what you've learned:

1. **Refactoring:** What makes code easier to maintain?
2. **Helper Functions:** How do helper functions improve code quality?
3. **Error Handling:** Why is it important to show WHERE errors occur?
4. **Modularity:** How does separating concerns make code better?
5. **Testing:** How does refactoring make code easier to test?

**Key takeaways:**
- Refactoring is essential for managing technical debt
- Helper functions make code reusable and testable
- Error handling must show WHERE errors occur, not just that they occurred
- Modular code is easier to understand, test, and maintain
- These skills are crucial for professional AI-assisted development

These skills ensure your code is production-ready and maintainable, even when using AI tools to generate code.

---

*Great work on refactoring your code! You've learned essential skills for professional development that you'll use throughout your career.*

## Progressive tips and templates

Use this section after you try the core path. If you use your own project, remove secrets and private data before you share it.

### Tip 1: Extract one behavior

Start with a helper that has one input, one action, and one return value.

### Tip 2: Keep external calls at the edge

Put API calls in a wrapper. Keep parsing and business rules in functions that can run without the API.


## Learning flow and CFU

Use this workflow for the lab.

1. Complete the core path before you start optional work.
2. Work on one step at a time. Use a 20-minute work block.
3. After each block, write one sentence: what changed, what you observed, or what you will check next.
4. If you are stuck for 10 minutes, stop. Record the symptom, two possible causes, and the smallest next check.
5. Use AI for explanation, review, or debugging. Keep the final code, evidence, and decisions in your own files.

### CFU check

Submit `lab_proof.md` with these five items:

- The lab goal and the artifact that you changed.
- One input or run and the evidence that it produced.
- The final output.
- One failure, limitation, or unanswered question.
- One reusable rule for your next lab.

Use short sentences. Name files, commands, inputs, and outputs. This check supports clear technical writing, focused task steps, and structured reflection.
