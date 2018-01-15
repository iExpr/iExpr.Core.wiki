# API

## Interfaces
+ **IExpr** : IEquatable<IExpr>
+ **IValue** : IExpr,IEquatable<IValue>
+ **ICallableValue** : IValue
+ **IIndexableValue** : IValue
+ **IContentValue** : IValue
+ **IAccessibleValue** : IValue
+ **IContainsValue** : IValue
+ **IOperation**

## Classes
### Expression Part

+ **ExprToken** : IExpr
    + **VariableToken** : IValue
        + **ConstantToken**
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
+ **ConcreteValue** : IValue
    + ReadOnlyConcreteValue
    + CollectionItemValue
+ **FunctionValue** : ICallableValue,IContentValue
    + **PreFunctionValue**
    + **RuntimeFunctionValue**
+ **CollectionValue** : IContainsValue,IEnumerable<CollectionItemValue>, IEnumerable<IValue>
    + **ListValueBase** : IList<IValue>, IIndexableValue
        + **ListValue**
    + **SetValueBase** : ISet<IValue>
        + **SetValue**
    + **TupleValueBase** : IIndexableValue
        + **TupleValue**

## Exceptions
+ **ExprException**
    + **UndefinedExecuteException**
    + **EvaluateException**
        + **UncertainArgumentException**
        + **NotValueException**
    + **ParseException**