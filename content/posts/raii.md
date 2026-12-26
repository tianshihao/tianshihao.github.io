+++
date = '2026-11-19T13:44:35+08:00'
draft = false
title = 'C++ 中的 RAII 与资源所有权'
tags = ['C++']
+++

## 0. 什么是 RAII

RAII（Resource Acquisition Is Initialization，资源获取即初始化）把资源的生命周期交给一个 C++ 对象管理。对象在构造时获取或接管资源，在析构时释放资源。局部对象离开作用域时会自动析构，因此正常返回、提前 `return` 和异常展开都能走同一条清理路径。

例如，`std::lock_guard` 在构造时对互斥量加锁，析构时解锁。把它声明在需要保护的代码块里，就能从变量的作用域看出锁持有多久。`std::unique_ptr` 管理的是独占所有权，析构时通过自己的删除器（deleter）释放所持资源。

## 1. 设置 deleter

要检查文件的第一个字节，可以用 `std::fopen()` 打开文件，把返回的 `std::FILE*` 交给 `std::unique_ptr` 管理，并指定用 `std::fclose()` 关闭文件。

```cpp
#include <cstdio>
#include <memory>

auto StartsWithByte(char const* path, unsigned char expected) -> bool {
  using FilePtr = std::unique_ptr<std::FILE, decltype(&std::fclose)>;
  FilePtr file{std::fopen(path, "rb"), &std::fclose};
  if (!file) {
    return false;
  }
  return std::fgetc(file.get()) == expected;
}
```

`decltype(&std::fclose)` 是删除器的类型，构造时传入的 `&std::fclose` 是实际调用的函数。打开成功后，`std::fgetc()` 通过 `file.get()` 取得文件指针并读取一个字节，函数返回时由 `file` 的析构函数关闭文件。打开失败时，`file` 为空，析构时会跳过删除器。

## 2. 提前返回时自动清理资源

一个数据可视化程序用颜色展示各城市的气温。每张图需要两份文件，一份记录各城市的温度，另一份指定每个温度区间的颜色。用户切换图表时，如果新数据读到了，配色文件却打不开，程序应该继续显示原图。

`TemperatureData` 和 `ColorMap` 分别负责读取温度和配色，各自的 `Load()` 在读取失败时返回 `false`。图表先用两个局部智能指针持有新对象。

```cpp
class TemperatureChart {
 public:
  auto Load(std::string const& data_path, std::string const& color_path) -> bool {
    auto data{std::make_unique<TemperatureData>()};
    if (!data->Load(data_path)) {
      return false;
    }
    auto colors{std::make_unique<ColorMap>()};
    if (!colors->Load(color_path)) {
      return false;
    }

    data_ = std::move(data);
    colors_ = std::move(colors);
    return true;
  }

 private:
  std::unique_ptr<TemperatureData> data_{};
  std::unique_ptr<ColorMap> colors_{};
};
```

如果温度数据已经读入，配色读取却失败，函数会提前返回。此时局部 `std::unique_ptr` 自动析构，销毁本次创建的对象并释放已读入的数据。这个清理过程体现了 RAII。原图能继续显示，是因为两次成员赋值都放在读取成功之后。

两份文件都读成功后，`std::move()` 将局部智能指针转换为右值引用，随后的移动赋值把所有权交给图表成员。两个局部指针随之变空，数据本身留在原处，由成员在下次替换数据或图表销毁时负责释放。把成员更新推迟到所有准备工作成功之后，这种安排叫 **先准备，成功后再提交** （prepare then commit）。
