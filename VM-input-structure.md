# VM Input class structure
VM의 입력으로 들어오게될 자료구조에 대해서 설계합시다.

##1. Abstract Syntax Tree
파싱을 끝내고 나서 우리가 얻고자 하는 자료구조입니다. 실제로 스크립트의 로직에 대한 내용을 담고 있는 클래스들이죠. 전체 코드는 파싱이 끝나고 나면 하나의 트리로 만들어지게 됩니다. VM은 이를 읽어 가면서 로직을 실행하게 됩니다. 일종의 중간코드라고 할 수 있겠네요.

일단은 완벽히 트리구조를 따라가는 것보다는, Statement들의 선형적인 리스트로 구성하는게 더 간결할 것 같다고 생각합니다.

###Statements
[BNF](apus 파서의 BNF)에서 'action_declaration' non-terminal들이 Statement에 1:1 대응됩니다. for, if(else), expression, assignment... 각자가 다 하는일이 다르니 각각 클래스를 만들되, Statement라는 하나의 추상 클래스를 공통 부모로 두도록 합니다.

Statement.h
```c++
class Statement {
public:
        
   Statement();
   virtual ~Statement();
        
   virtual void Execute() = 0;

private:
};

``` 

`Execute()` 라는 멤버 함수를 하나 둬서, 자식들이 각자 맡은 일을 하게 합니다.

for_statement.h
```C++
class ForStatement : public Statement {
    public:

        ForStatement();
        virtual ~ForStatement();

        virtual void Execute() override;

    private:

        std::shared_ptr<Expression> initialization_;
        std::shared_ptr<Expression> termination_;
        std::shared_ptr<Expression> increment_;

        std::shared_ptr<Block>      body_;
    };
```
이 클래스에서 `Execute()`는 for문을 실행시키는 로직이 들어가야 하겠죠

```C++
void ForStatement::Execute() {
    initialization_->Evaluate();

    while(termination_->Evaluate()){
    body_->Execute();
    increment_->Evaluate();
    }
}
```

if문도 마찬가지로 하나의 클래스가 이를 담당할 수 있습니다.

```C++
class IfStatement : public Statement {
    public:
        IfStatement();
        virtual ~IfStatement();

        virtual void Execute() override;

    private:
        std::shared_ptr<Expression> condition_;

        std::shared_ptr<Block> true_block_;
        std::shared_ptr<Block> false_block_;
    };

void IfStatement::Execute() {
        if( condition_->Evaluate() ) {
            true_block_->Execute();
        }
        else {
            false_block_->Execute();
        }
    }
```
이런식으로 말이죠.

최종적으로는 이 Statement들의 리스트를 하나씩 순회하면서, Execute()함수를 불러주면 되도록 하는 의도입니다.

###Expressions
수식들은 단순 선형 구조를 따르기 보단, 트리 구조를 따르는게 낫다고 생각했습니다. 

```C++
class Expression {
    public:

        enum Type {
            EXP_NONE, EXP_OR, EXP_AND, EXP_EQL,
            EXP_NEQ, EXP_LSS, EXP_GTR, EXP_LEQ,
            EXP_GEQ, EXP_LSHIFT, EXP_RSHIFT, EXP_ADD,
            EXP_SUB, EXP_MUL, EXP_DIV, EXP_MOD, EXP_NOT
        };

        Expression(Type type = EXP_NONE);
        virtual ~Expression();

        virtual Type getType() { return type_; }
        virtual std::shared_ptr<Value> Evaluate() = 0;

    protected:
        Type type_;
    };
```

Statement들을 실행해 나가다가, 수식의 값이 필요할때면 `Expression::Evaluate()`함수를 호출합니다. 함수 내부에서 수식을 계산해서 (만약 자식이 있다면 그것도) 최종 결과 값을 반환하게 합니다. 

수식에는 이항 연산이 필요한 수식과, 단항 연산만이 필요한 수식이 있습니다. 이 두 가지 종류의 수식을 각각의 클래스로 파생시킵니다. 그리고 이항수식, 단항수식 각각의 `Evaluate()` 내부에선 Type에 따라 분기해서 지정한 연산을 수행합니다. EXP_ADD타입이면 더하고, EXP_DIV타입이면 나누고. 이런식이죠.

```c++
// 이항 연산만을 담당하는 클래스 입니다.
class BinaryExpression : public Expression {
public:
    BinaryExpression(Type type,
                     std::shared_ptr<Expression> leftExpression,
                     std::shared_ptr<Expression> rightExpression);
    virtual ~BinaryExpression();
    virtual std::shared_ptr<Value> Evaluate() override;
private:
    std::shared_ptr<Expression> lExpression_;
    std::shared_ptr<Expression> rExpression_;
};

// 단항 연산만을 담당하는 클래스 입니다.
class UnaryExpression : public Expression {
public:
    UnaryExpression(Type type,
                    std::shared_ptr<Expression> expression);
    virtual ~UnaryExpression();
    virtual std::shared_ptr<Value> Evaluate();
private:
    std::shared_ptr<Expression> expression_;
};
```

우선은 덧셈에 대한 로직만 작성해 봤습니다. 이렇게 switch-case로 분기합니다.

```C++
std::shared_ptr<Value> BinaryExpression::Evaluate() {
    std::shared_ptr<Value> result = nullptr;
    std::shared_ptr<Value> lValue = lExpression_->Evaluate();
    std::shared_ptr<Value> rValue = rExpression_->Evaluate();
    switch (type_) {
        case EXP_ADD: {
            result = lValue->OperateAdd(rValue);
            break;
        }
        default: {
            result = nullptr;
            break;
        }
    }
    return result;
}
```


###Values
실제로 값을 저장하고 있는 클래스들이 필요합니다. 이를 Value라는 이름의 추상클래스로 하나로 묶고, 각 타입에 대한 클래스는 이를 기반으로 파생시켜 나가는 방법으로 구성하고자 합니다.

```c++
class Value {
    public:

        enum Type {
            Signed,
            Unsigned,
            Float,
            Byte,
            Character,
            String,
            UserDefined
        };

        Value(int size = 0) : size_(size) {}
        virtual ~Value(){}

        // returns type of current object
        virtual Type getType() const = 0;

        // Deep Copy function
        inline virtual std::shared_ptr<Value> Copy() const { return nullptr; }

        inline int getSize() { return size_; }

        virtual std::shared_ptr<Value> OperateAdd(
                const std::shared_ptr<Value>& right) const {return nullptr;}
        virtual std::shared_ptr<Value> OperateSub(
                const std::shared_ptr<Value>& right) const {return nullptr;}
        virtual std::shared_ptr<Value> OperateMul(
                const std::shared_ptr<Value>& right) const {return nullptr;}
        virtual std::shared_ptr<Value> OperateDiv(
                const std::shared_ptr<Value>& right) const {return nullptr;}
        virtual std::shared_ptr<Value> OperateMod(
                const std::shared_ptr<Value>& right) const {return nullptr;}

    protected:
        int size_;
    };
```

모든 변수가 가지고 있는 속성인 타입과, 크기 (8? 16? 32? 64?)를 가지고 있는 부모 클래스 입니다. 예를들어 Signed 값에 대해선 다음과 같은 클래스를 파생시킬 수 있습니다.

```C++
class SignedValue : public Value {
    public:
        SignedValue(int64_t value, int size = 64) : value_(value), Value(size) { }
        virtual ~SignedValue() {}

        virtual Type getType() const {
            return Signed;
        }

        virtual std::shared_ptr<Value> Copy() const {
            return std::make_shared<SignedValue>(value_, size_);
        }

        int64_t getValue() { return value_; }

        virtual std::shared_ptr<Value> OperateAdd(const std::shared_ptr<Value>& right) const;
        virtual std::shared_ptr<Value> OperateSub(const std::shared_ptr<Value>& right) const;
        virtual std::shared_ptr<Value> OperateMul(const std::shared_ptr<Value>& right) const;
        virtual std::shared_ptr<Value> OperateDiv(const std::shared_ptr<Value>& right) const;
        virtual std::shared_ptr<Value> OperateMod(const std::shared_ptr<Value>& right) const;

    protected:
        int64_t value_;
    };
```

만약 변수의 값을 참조한다면 아래 심볼테이블의 인덱스 정도를 가지고 있는게 괜찮지 않을까 싶네요.

##2. Symbol Table
Yacc(Bison)에서 semantic 검사를 할때, 그리고 VM이 돌아가면서 변수를 참조할때 필요한 자료구조가 바로 심볼 테이블 입니다. 변수의 이름을 Key삼아 변수에 대한 정보를 찾을 수 있는 자료구조가 되어야 합니다.

각 블록마다 하나씩 심볼테이블을 가지고 있게 합니다.

| ID     | TYPE     | Location | value (pointer) |
| ------ | -------- | -------- | ----- |
| x      | variable | 1        | ..... |
| header | userdata | 2        | ..... |
| print  | function | 3        | ..... |