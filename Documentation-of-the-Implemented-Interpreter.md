Hi! I will be describing the code that I have implemented in order to make it more readable.
# Project Structure
The project is structures as follows:
1. The default package has the MainClass which is used to test the interpreter.
2. The Sentence package contains the Sentence class which serves as a Data Structure for storing text and the associated Tokens of the text.
3. The Token package contains the structure of a Token as described in the Token class, as well as a Tokenizer class which converts a sentence to a list of Tokens
4. The Utils package contains methods for reading and writing off files, reading and writing onto consoles etc. 


# Project Flow

### Step 1: Convert Input strings to In House Sentence Objects.
### Step 2: Tokenize the given inputs into custom tokens.
#### Types of Tokens:
* INTEGER : Integer Term
* MULTIPLY : Representation of *
* DIVIDE : Representation of /
* PLUS : Representation of +
* MINUS : Representation of -
* EQUALS : Representation of =
* OPENBRACE : Representation of (
* CLOSEBRACE: : Representation of )
* PRINT : print statements
* VARIABLE : variables such as 'x' 'y' 'num1' etc.

### Step 3 : Remove whitespace tokens. 
This is done as we can effectively have the same rules for expressions such as `2+3` or `2  + 3`

### Step 4 : Interpret the tokenized sentences:
The following is part of the algorithm that is implemented:
1. Handling expressions with variables
2. Handling expressions with numbers
3. Handling print statements
4. Handling precedence in operations
5. Bracket matching and handling of expressions

If there is a error in syntax or parsing any of the inputs, the system would throw an error. 


Logic for Evaluating:
`STEP A : When Tokens are still being read in`
```

Go one token at a time.
switch(token):
case "INTEGER" : push on operand stack
case "VARIABLE": update the variable hashmap and push the variable onto the variable stack.
case "OPERATOR" : if +,-,=,*,/ then push to operator stack.
case "OPEN BRACE" : push onto operator stack
case " CLOSE BRACE": 
   while(operatorStack.peek() != OPENBRACE) {
     num1 = pop 1st operand; num2 = pop 2nd operand;
     operator = pop 1st operator
     result = computeResult(num1,num2,operator)
     push result to operand stack
   }
CASE "OPERATOR": 
   while(opeatorStack.isNotEmpty() && opeatorStack.peek().hasPrecedence(this) {
     operator = pop 1st operator
     num1 = pop 1st operand; num2 = pop 2nd operand;
     result = computeResult(num1,num2,operator)
     push result to operand stack
   }
push current Token onto operator stack 
```
`STEP B : When Tokens are completely read`
```
While the operator stack is not empty,
1. Pop the first operator from the operator stack.
2. Pop the operand stack and get the two operands.
3. Apply the operator to the operands.
4. Push the result onto the value stack.
```

### Execution Files:
1. MainClass.java : The main file that can be used as a reference to call the Tokenizer and Interpreter API
2. CompilerTester.java : The main file for JUnit Testcases