# 这是测试一级标题
# 一.cpp基础学习
## 1.属性与行为
```c++
class hero{
public: //访问权限 public private protected
int PH1;//属性（成员变量）
int PH2;
void addph(int ph);//行为（成员函数）
void subph(int ph);
}
```
## 2.访问权限
公共权限 public 类内可以访问，类外也可以访问  
保护权限 protected 类内可以访问，类外不可以访问  子类可以访问  
私有权限 private 类内可以访问，类外不可以访问  子类不可以访问  
（涉及到继承的机制）
## 3.class和struct
struct 默认是公有的
class 默认是私有的
## 4.属性私有化
