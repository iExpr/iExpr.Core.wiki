# API

## Interfaces
+ **IExpr** : IEquatable<IExpr>
+ **IValue** : IExpr,IEquatable<IValue>
+ **IEnumerableValue** : IValue,IEnumerable<IValue>
+ **ICallableValue** : IValue
+ **IIndexableValue** : IValue
+ **IContentValue** : IValue
+ **IAccessibleValue** : IValue
+ **IOperation**
+ **IHasValue**

### With Operations

+ **IContainsValue** : IValue
+ **ICountableValue** : IValue
+ **IAdditive**
+ **ISubtractive**
+ **IMultiplicable**
+ **IDivisible**
+ **IMouldable**
+ **IPowerable**

## Classes
### Expression Part

+ **ExprToken** : IExpr
    + **VariableToken** : IValue
        + **ConstantToken** : IHasValue
    + **ModifierToken**
+ **ExprNode** : IExpr
    + **ExprNodeAccess**
    + **ExprNodeIndex**
    + **ExprNodeContent**
    + **ExprNodeCall**
    + **ExprNodeBinaryOperation**
        + **ExprNodeSingleOperation**
+ **Operator** : IOperation

### Value Part

+ **NativeExprValue** : IValue
+ **ConcreteValue** : IValue,IHasValue
    + **ReadOnlyConcreteValue**
    + **CollectionItemValue**
+ **FunctionValue** : ICallableValue,IContentValue
    + **PreFunctionValue**
    + **RuntimeFunctionValue**
+ **CollectionValue** : IContainsValue,IEnumerable<CollectionItemValue>,IEnumerable<IValue>
    + **ListValueBase** : IList<IValue>, IIndexableValue
        + **ListValue**
    + **SetValueBase** : ISet<IValue>
        + **SetValue**
    + **TupleValueBase** : IIndexableValue
        + **TupleValue**
+ **ClassValue** : Dictionary<string,CollectionItemValue>, IAccessibleValue
    + **PreClassValue**
+ **EnumeratorValue** : IAccessibleValue,IEnumerableValue
    + **PreEnumeratorValue**

### Parser Part

+ **TokenChecker**
    + **TokenCheckerSelector** 
    + **RealNumberTokenChecker**
    + **OperatorTokenChecker**
    + **VariableTokenChecker**
    + **StringTokenChecker**
    
## Exceptions
+ **ExprException**
    + **UndefinedExecuteException**
    + **EvaluateException**
        + **UncertainArgumentException**
        + **NotValueException**
        + **ChangeReadOnlyValueException**
        + **AccessFailedException**
        + **CallFailedException**
        + **IndexFailedException**
        + **ContentFailedException**
        + **InvalidExpressionException**
        + **WrongArgumentCountException**
        + **UncertainArgumentException**
    + **ParseException**
        + **RelatedExpressionNotFoundException**
        + **IncompleteExpressionException**
        + **UnexpectedExpressionException**
        + **ExtraBracketException**
        + **UnrecognizedTokenException**
+ **IgnoredException**

## Operations
> iExpr.Exprs.Core

### CoreOperations

+ List
+ Set
+ Tuple
+ Length
+ Lambda
+ In
+ HasVariable
+ Class
+ Iterator

### CompareOperations

+ Equal
+ Unequal
+ Bigger
+ Smaller
+ NotBigger
+ NotSmaller

### ArithmeticOperations

+ Plus
+ Minus
+ Multiply
+ Divide
+ Mod
+ Pow