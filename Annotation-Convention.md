이 페이지는 본 repo의 *Comment Annotation Convention*를 다룹니다. [https://danpatpang.github.io/tip/2018/04/12/Tip_java_comment/](https://danpatpang.github.io/tip/2018/04/12/Tip_java_comment/) , [https://kukuta.tistory.com/388](https://kukuta.tistory.com/388), ChatGPT를 참조했습니다. ([영어 버전](https://github.com/Orb-H/Ronnya/wiki/Annotation-Convention#english-version))

## `종류`

- `모듈 주석`: 모듈 전체에 대한 주석
- `클래스 주석`: 클래스에 대한 주석
- `함수 주석`: 함수/멤버함수에 대한 주석

## `규칙`

1. **명확하고 간결하게 작성:**
   - 이해하기 쉬운 주석을 작성합니다.
   - 주석을 간결하게 유지하고 가치 있는 정보에 중점을 둡니다.

2. **왜(WHY)를 설명하고 무엇(WHAT)을 피하기:**
   - 코드의 이유 또는 목적을 명확히하고 무엇을 하는지만 설명하지 않습니다.
   - 주석에서 코드의 기능을 중복해서 설명하지 않습니다.

3. **불필요한 주석 피하기:**
   - 명백하거나 자명한 코드에 주석을 달지 않습니다.
   - 복잡한 논리, 직관적이지 않은 결정, 또는 잠재적인 문제점을 강조하기 위해 주석을 사용합니다.

4. **주석 업데이트:**
   - 주석을 주기적으로 검토하고 최신 상태로 유지합니다.
   - 더 이상 필요하지 않은 주석은 제거합니다.

5. **가정 및 제약사항 문서화:**
   - 코드가 의존하는 가정이나 제약사항을 명시적으로 기술합니다.
   - 설계 결정의 이해를 돕기 위한 맥락을 제공합니다.

6. **과도한 주석 피하기:**
   - 필요한 곳에만 주석을 추가합니다.
   - 과도한 주석은 코드를 혼란스럽게 만들고 가독성을 낮출 수 있습니다.

## `종류별 규칙`
- 긴 주석의 경우 블록 형태로 작성합니다. 이때 들여쓰기는 설명하고자 하는 파트와 같은 레벨을 유지합니다.
- 짧은 주석의 경우 코드 바로 위에 같은 레벨의 들여쓰기로 작성합니다.
- 매우 짧은 주석의 경우 코드의 맨 뒤에 trailing의 형태로 작성합니다.
- TODO가 필요할 경우 TODO를 하이라이트로 명시합니다.
- 코드를 가져왔거나 설명이 필요할 경우 해당 링크를 작성합니다.
### 모듈 주석
- 모듈의 시작부에 작성합니다.
- 작성자를 명시합니다.
- TODO를 하이라이트로 명시합니다.

### 클래스 주석
- 클래스 정의문 바로 아래에 작성합니다.
- 해당 클래스에 대한 기능과 용도를 명시합니다.
- 멤버변수의 경우 변수 상단에 블록주석으로 설명합니다. 이때 용도, 제한사항등을 기술합니다.
- 멤버 함수는 각자 함수가 존재하는 곳에서 따로 설명합니다. 클래스 정의문 아래에 작성하지 않습니다.

### 함수 주석
- 함수 정의문 바로 아래에 작성합니다.
- 블록 주석을 이용합니다.
- 메서드 기능 설명은 한,두줄로 간결하게 작성합니다.
- 메서드의 파라미터를 type명과 변수명을 적고 간략하게 설명합니다.
- 리턴 변수, 예외사항 등을 설명합니다.

## `예시`

### 모듈 주석
```python
"""
ronnya by Orb-H, omija_tea

Summary:
summary of module

Version History:
- v1.0 (2022-01-01): write history, bug fix history

TODO:
- a
- b

External:
https://kukuta.tistory.com/388
"""
```
### 클래스 주석
```python
class Calculator:
    """
    Summary:
    This class represents a simple calculator with basic arithmetic operations.

    Usage:
    Instantiate this class to perform arithmetic calculations.
    """

    def __init__(self):
        """
        Initializes the Calculator with a default result value of 0.
        """
        self.result = 0.0
```
### 함수 주석
```python
    def add(self, a: float, b: float) -> float:
        """
        Adds two numbers and updates the result.

        Args:
            a (float): The first number.
            b (float): The second number.

        Returns:
            float: The result of the addition.
        """
        self.result = a + b
        return self.result
```

---

---

# English version

This page covers the *Comment Annotation Convention* for this repository. Referenced from [https://danpatpang.github.io/tip/2018/04/12/Tip_java_comment/](https://danpatpang.github.io/tip/2018/04/12/Tip_java_comment/) , [https://kukuta.tistory.com/388](https://kukuta.tistory.com/388), and inspired by ChatGPT.

## `Types`

- `Module Comment`: Comments for the entire module.
- `Class Comment`: Comments for classes.
- `Function Comment`: Comments for functions/methods.

## `Rules`

1. **Write Clearly and Concisely:**
   - Write comments that are easy to understand.
   - Keep comments concise, focusing on providing valuable information.

2. **Explain Why, Not What:**
   - Clarify the rationale or purpose behind the code, not just what the code does.
   - Avoid duplicating the code's functionality in comments.

3. **Avoid Unnecessary Comments:**
   - Don't comment on obvious or self-explanatory code.
   - Use comments for complex logic, non-intuitive decisions, or to highlight potential pitfalls.

4. **Update Comments:**
   - Regularly review and update comments to keep them relevant.
   - Remove unnecessary comments.

5. **Document Assumptions and Constraints:**
   - Explicitly state any assumptions or constraints the code relies on.
   - Provide context that helps others understand the reasoning behind design decisions.

6. **Avoid Excessive Comments:**
   - Only add comments where necessary.
   - Avoid over-commenting, as it can clutter the code and reduce readability.

## `Type-specific Rules`
- For long comments, use block format. In this case, maintain the same level of indentation as the part you are explaining.
- For short comments, write them directly above the code with the same level of indentation.
- For very short comments, use a trailing format at the end of the code.
- Highlight TODOs with the TODO tag.
- Include links when referencing code sources or requiring explanation.

### Module Comment
- Place at the beginning of the module.
- Specify the author.
- Highlight TODOs.

### Class Comment
- Place immediately below the class definition.
- Specify the functionality and purpose of the class.
- For member variables, provide block comments above the variable. Describe the purpose, limitations, etc.
- Describe each member function where the function is defined, not below the class definition.

### Function Comment
- Place immediately below the function/method definition.
- Use block comments.
- Provide a concise description of the method's functionality in one or two lines.
- Briefly describe the method's parameters with type and variable names.
- Describe return variables, exceptions, etc.

## `Example`

### module comment
```python
"""
ronnya by Orb-H, omija_tea

Summary:
summary of module

Version History:
- v1.0 (2022-01-01): write history, bug fix history

TODO:
- a
- b

External:
https://kukuta.tistory.com/388
"""
```
### class comment
```python
class Calculator:
    """
    Summary:
    This class represents a simple calculator with basic arithmetic operations.

    Usage:
    Instantiate this class to perform arithmetic calculations.
    """

    def __init__(self):
        """
        Initializes the Calculator with a default result value of 0.
        """
        self.result = 0.0
```
### function comment
```python
    def add(self, a: float, b: float) -> float:
        """
        Adds two numbers and updates the result.

        Args:
            a (float): The first number.
            b (float): The second number.

        Returns:
            float: The result of the addition.
        """
        self.result = a + b
        return self.result
```