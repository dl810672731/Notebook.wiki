## 什么是事务传播？
当涉及到多个事务的场景时，事务的传播机制决定了事务是如何在不同的方法之间传播的。

在MySQL中，事务的传播行为可以通过@Transactional注解来设置。下面是几种常见的事务传播行为：

1. REQUIRED（默认）：如果当前没有事务，则创建一个新的事务。如果已经存在一个事务，则加入到该事务中。这是最常用的传播行为，默认情况下，方法在一个事务中运行。

2. REQUIRES_NEW：创建一个新的事务，并挂起当前事务（如果存在）。新的事务独立于当前事务，不受其影响。如果存在一个父事务，新的事务不会参与父事务的回滚。

3. SUPPORTS：如果当前存在一个事务，则加入到该事务中执行。如果当前没有事务，则以非事务方式执行。这种传播行为适用于不需要强制要求事务的场景。

4. NOT_SUPPORTED：以非事务方式执行操作。如果当前存在一个事务，则挂起该事务，执行操作后再恢复原事务。

5. MANDATORY：如果当前存在一个事务，则加入到该事务中执行。如果当前没有事务，则抛出异常。这种传播行为适用于必须要求事务的场景。

6. NEVER：以非事务方式执行操作。如果当前存在一个事务，则抛出异常。这种传播行为适用于必须禁止事务的场景。

7. NESTED：如果当前存在一个事务，则在嵌套事务中执行。如果当前没有事务，则创建一个新的事务。嵌套事务可以通过保存点进行回滚，而不会影响到外部事务的提交。

选择适当的事务传播行为取决于具体的业务需求和场景。通过设置事务的传播行为，可以控制事务的边界和隔离性，确保事务的一致性和可靠性。

## 原生怎么写？

在MySQL中，如果不使用注解的方式，你可以使用以下步骤来实现事务的传播：

1. 手动开启事务：使用START TRANSACTION语句手动开启一个事务。

2. 设置事务的隔离级别：使用SET TRANSACTION ISOLATION LEVEL语句设置事务的隔离级别。例如，设置为REPEATABLE READ级别：SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

3. 执行SQL语句：在事务中执行需要进行的SQL语句。可以使用BEGIN和END来定义事务的边界，之间的SQL语句都属于同一个事务。

4. 判断事务结果并提交或回滚：根据SQL语句的执行结果来判断是否提交或回滚事务。使用COMMIT语句提交事务，使用ROLLBACK语句回滚事务。

下面是一个示例：

```sql
START TRANSACTION; -- 开启事务
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ; -- 设置事务的隔离级别

-- 执行SQL语句
INSERT INTO table1 (col1, col2) VALUES (value1, value2);
UPDATE table2 SET col1 = value1 WHERE col2 = value2;

-- 判断事务结果并提交或回滚
IF <some condition> THEN
    COMMIT; -- 提交事务
ELSE
    ROLLBACK; -- 回滚事务
END IF;
```

在这个示例中，你可以根据具体的业务逻辑来判断是否要提交或回滚事务。如果满足某个条件，则执行COMMIT提交事务；否则，执行ROLLBACK回滚事务。

请注意，以上示例中的<some condition>需要根据你的实际需求进行替换。


## 案例：
### NESTED
对于NESTED传播行为，方法B可以自行决定是否提交或回滚事务。在方法B中，可以通过捕获异常并调用`TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`方法来将事务标记为回滚状态。

以下是对示例代码的补充描述：

```java
@Transactional
public class TransactionalService {

    @Autowired
    private PlatformTransactionManager transactionManager;

    public void methodA() {
        DefaultTransactionDefinition transactionDefinition = new DefaultTransactionDefinition();
        transactionDefinition.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
        TransactionStatus transactionStatus = transactionManager.getTransaction(transactionDefinition);
        
        try {
            // 执行一些操作
            methodB();
            // 执行一些操作

            if (!transactionStatus.isRollbackOnly()) {
                transactionManager.commit(transactionStatus);
            } else {
                transactionManager.rollback(transactionStatus);
            }
        } catch (Exception ex) {
            transactionManager.rollback(transactionStatus);
            throw ex;
        }
    }

    @Transactional(propagation = Propagation.NESTED)
    public void methodB() {
        try {
            // 执行一些操作

            // 决定是否提交事务
            if (shouldCommit()) {
                transactionManager.commit(TransactionAspectSupport.currentTransactionStatus());
            } else {
                transactionManager.rollback(TransactionAspectSupport.currentTransactionStatus());
            }
        } catch (Exception ex) {
            // 标记当前事务为回滚状态
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
            throw ex;
        }
    }

    private boolean shouldCommit() {
        // 根据业务逻辑判断是否提交事务
        // 返回true表示提交事务，返回false表示回滚事务
    }
}
```

在这个示例中，方法B使用`@Transactional(propagation = Propagation.NESTED)`注解，表示在一个嵌套事务中执行。

在方法A中，我们通过`TransactionStatus.isRollbackOnly()`方法来判断事务是否已经被标记为回滚状态。如果没有被标记为回滚状态，则调用`transactionManager.commit()`方法提交事务；否则，调用`transactionManager.rollback()`方法回滚事务。

在方法B中，我们使用`TransactionAspectSupport.currentTransactionStatus()`来获取当前方法所在的事务状态。通过调用`shouldCommit()`方法，可以根据业务逻辑来决定是否提交事务。如果`shouldCommit()`方法返回true，则调用`transactionManager.commit()`方法提交事务；如果返回false，则调用`transactionManager.rollback()`方法回滚事务。

通过这种方式，方法B可以自行决定是否提交或回滚事务，并且方法A也可以根据事务状态来决定是否提交或回滚整个外部事务。

希望这个补充描述能够帮助你理解方法B如何自行决定提交或回滚事务，以及方法A如何根据事务状态决定提交或回滚整个外部事务。如果还有其他问题，请随时提问。




## `PROPAGATION_REQUIRES_NEW`和`PROPAGATION_NESTED` 的区别
`PROPAGATION_REQUIRES_NEW`和`PROPAGATION_NESTED`都是Spring事务传播行为的选项，但它们之间存在一些区别。

`PROPAGATION_REQUIRES_NEW`表示每个方法调用都会创建一个新的独立事务。如果当前存在事务，那么该事务将被挂起，并在方法执行完后恢复。这意味着`PROPAGATION_REQUIRES_NEW`总是会启动一个新的事务，无论外部是否已经存在事务。

`PROPAGATION_NESTED`表示每个方法调用都在一个已存在的事务中执行。如果当前存在事务，那么该方法将在当前事务的嵌套事务中执行。嵌套事务是外部事务的一部分，并且具有独立的保存点。如果嵌套事务回滚，它将回滚到嵌套事务的保存点，但不会影响外部事务的提交或回滚。

下面是对`PROPAGATION_REQUIRES_NEW`和`PROPAGATION_NESTED`的主要区别的总结：

1. 事务的独立性：`PROPAGATION_REQUIRES_NEW`总是启动一个新的独立事务，而`PROPAGATION_NESTED`在当前事务中创建一个嵌套事务。
2. 事务的挂起：`PROPAGATION_REQUIRES_NEW`会挂起当前事务，执行完后再恢复，而`PROPAGATION_NESTED`不会挂起当前事务，而是在当前事务的上下文中执行。
3. 回滚的影响范围：`PROPAGATION_REQUIRES_NEW`的回滚只会影响自己的事务，而`PROPAGATION_NESTED`的回滚只会回滚到嵌套事务的保存点，不会影响外部事务的提交或回滚。

选择使用`PROPAGATION_REQUIRES_NEW`还是`PROPAGATION_NESTED`取决于具体的业务需求。如果需要在方法内部独立控制事务的提交和回滚，并且希望方法的事务不受外部事务的影响，可以选择`PROPAGATION_REQUIRES_NEW`。如果需要在方法内部创建一个嵌套事务，并且希望嵌套事务的回滚不会影响外部事务的提交或回滚，可以选择`PROPAGATION_NESTED`。


