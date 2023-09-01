# BOOK API参考

# 查找书籍
## 定义
| method | endpoint | permission |
|--|--|--|
| GET | /books | import |

## 查询字符串
| key | type | description |
|--|--|--|
| title | string | title of the book |
| author | string | login name of the book author |

## 说明
主要用于搜索单本书
目前如果不提供`title`和`author`，将不返回任何信息

## 返回
> 因为仍在开发，输出样式可能多变，暂不展示，下同

# 获取一本书
## 定义
| method | endpoint | permission |
|--|--|--|
| GET | /books/\<bookId\> | import |

# 导入书籍
## 定义
| method | endpoint |
|--|--|
| POST | /books |

## 查询字符串
| key | type | description |
|--|--|--|
| force | bool | force a duplicate insert on conflict, default false |

## 请求体
### content type
`application/json`

### sample

```json
{
    "title": "book title",
    "excerpt": "book excerpt",
    "author": "the author",
    "genres": [1,2,3],
    "tags": ["tag1", "tag2"],
    "volumes": [
        {
            "title": "volume1",
            "chapters": [
                {
                    "title": "chapter1",
                    "content": "lorem..."
                },
                {
                    "title": "chapter2",
                    "content": "lorem..."
                }
            ]
        },
        {
            "title": "volume2",
            "chapters": []
        }
    ]
}
```

### root node
| key | type | required | description |
|--|--|--|--|
| title | string | ✅ | title of the book |
| author | string | ✅ | login name of the book author, create if not exists |
| excerpt | string | | |
| genres | int[] | | must be id of genre, error if not exists |
| tags | string[] | | create if not exists |
| volumes | object[] | ✅ | |

### volumes node
| key | type | required | description |
|--|--|--|--|
| title | string | ✅ | title of the volume |
| chapters | object[] | ✅ | |

### chapters node
| key | type | required | description |
|--|--|--|--|
| title | string | ✅ | title of the chapter |
| content | string | | |

## 说明
Book的POST请求默认是幂等的，也就是会阻止名称、作者完全重复的书籍插入
如果需要强制插入，请指定查询字符串参数

## 成功返回
- 201 created + Location header
- 插入的书籍数据（除content）

# 修改一本书
该API将对整本书进行增删改，请务必传输所有数据

## 定义
| method | endpoint | permission |
|--|--|--|
| PUT | /books/\<bookId\> | import |

## 请求体
### content type
`application/json`

### root node
| key | type | required | description |
|--|--|--|--|
| id | string | ✅ | |
| title | string | | title of the book |
| excerpt | string | | |
| genres | int[] | | must be id of genre, error if not exists |
| tags | string[] | | create if not exists |
| volumes | object[] | ✅ | |

### volumes node
| key | type | required | description |
|--|--|--|--|
| id | string | ✅ | |
| title | string | | title of the volume |
| chapters | object[] | ✅ | |

### chapters node
| key | type | required | description |
|--|--|--|--|
| id | string | ✅ | |
| title | string | | title of the chapter |
| content | string | | |

### WARNING
1. all empty string will be ignored
2. volume/chapter will be **removed** if not in body
3. volume/chapter order in body will be applied as menu order

# 获取封面
## 定义
| method | endpoint | permission |
|--|--|--|
| GET | /books/\<bookId\>/cover | import |

# 上传封面

## 定义
| method | endpoint | permission |
|--|--|--|
| POST | /books/\<bookId\>/cover | import |

> 因为PHP的缺陷，不得不使用POST上传文件
> 但该操作是幂等的，每次上传都会删除之前的封面图

## 请求体
### content type
`multipart/form-data`

### values
| key | type | required | description |
|--|--|--|--|
| src | image(binary) | ✅ | |