```java
@Controller
@RequestMapping("/category")
public class CategoryController {

	@Autowired
	CategoryService categoryService;
	
	@GetMapping(value="/all")
	public String viewAll(Model model){
		
		List<Category> list = new ArrayList<Category>();
		list = categoryService.getAll();
		
		model.addAttribute("category", list);
		
		return "category";
	}
}

```

```java
@Service
public class CategoryServiceimpl implements CategoryService {
	@Autowired
	CategoryDao categoryDao;
		
	@Override
	public List<Category> getAll() {
		List<Category> list = new ArrayList<Category>();
		list = categoryDao.selectAll();
		
		return list;
	}
}
```

```java
@Repository
public class CategoryDao {
    private NamedParameterJdbcTemplate jdbc; 
    private RowMapper<Category> rowMapper 
        = BeanPropertyRowMapper.newInstance(Category.class); 

    final static String SELECT_ALL = "SELECT id, name FROM category ORDER BY id";
    
    public CategoryDao(DataSource dataSource) {
        this.jdbc = new NamedParameterJdbcTemplate(dataSource); 
    }
 
    public List<Category> selectAll() {
    	return jdbc.query(SELECT_ALL, rowMapper);
    }
}

```

```java
public class Category {
	
	private int id;
	private String name;
	
	public Category() {
	}
	
	public Category(String name) {
		this.name = name;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	@Override
	public String toString() {
		return "Category [id=" + id + ", name=" + name + "]";
	}	
}

```

```html
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" 
   "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Category Page</title>
<link href="/resources/css/category.css" rel="stylesheet">
</head>
<body>
<div class="header-nav">
	<h2>카테고리 관리</h2>
</div>
<div class="Category-table-wrap" align="center">
	<br>
	<table>
<c:forEach var="cateList" items="${category}">
		<tr>
			<td>${cateList.name}</td>
			<td><input type="button" value="수정" class="btnCate" 
                               onclick="updateCategory('${cateList.id}', '${cateList.name}')"></td>
			<td><input type="button" value="삭제" class="btnCate" 
                              onclick="deleteCategory(${cateList.id})"></td>
		</tr>
</c:forEach>
	</table>
</div>
<script src="/resources/js/jquery-3.1.1.min.js" type="text/javascript"></script>
</body>
</html>
```