## 示例代码：

```java
@Mapper
public interface EmpMapper {//声明该接口为Mybatis持久层接口
    
@Select("select e.*,d.name deptName from emp e left outer join dept d on e.dept_id = d.id  order by e.update_time desc")
    List<Emp> listEmp();
}
```



```java
@Service
public class EmpServiceImpl implements EmpService { //声明该类为逻辑处理类

    //依赖注入
    private final EmpMapper empMapper;

    @Autowired
    public EmpServiceImpl(EmpMapper empMapper) {
        this.empMapper = empMapper;
    }

    @Override
    public pageResult listEmp(Integer page, Integer pageSize) {

        //使用PageHelper来实现分页操作
        //传递分页参数
        PageHelper.startPage(page,pageSize);
		//对第一条sql语句进行拦截并改写		
        Page<Emp> p = (Page<Emp>) empMapper.listEmp();
        
        //第二次调用listEmp()，PageHelper不会进行拦截拼接处理，会根据原来的sql语句执行
        emp.Mapper.listEmp();
        
		//拿到总记录数和指定分页的员工字段信息集合来创建分页结果集对象
        return new pageResult(p.getTotal(),p.getResult());

    }
}
```



## 实现机制：

![](G:\JavaWeb\asset\PageHelper的实现机制（1）.png)

![PageHelper的实现机制（2）](G:\JavaWeb\asset\PageHelper的实现机制（2）.png)

![PageHelper的实现机制（1）](G:\JavaWeb\asset\PageHelper的实现机制（3）.png)

**补充：不要对`PageHelper`要拦截处理的`sql`语句加上分号，否则无法拼接`limit`关键字进行分页查询。**

```sql
SELECT * FROM emp ORDER BY update_time DESC; LIMIT 0, 10    ❌加上;无法进行进行sql语句拼接
```

