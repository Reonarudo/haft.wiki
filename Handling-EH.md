Test code:

`__attribute__((noinline))`
`int will_Throw_An_Exception(int argument){`
    `throw argument;`
    `return 1;`
`}`
`__attribute__((noinline))`
`int runs_After_Exception_Is_Caught(int argument){`
    `return 2+argument;`
`}`

`int main(){`
    `int result=42;`
    `try {`
        `result=will_Throw_An_Exception(result);`
    `} catch (int exception_value) {`
        `result=runs_After_Exception_Is_Caught(exception_value);`
    `}`
    
    `return result;`
`}`