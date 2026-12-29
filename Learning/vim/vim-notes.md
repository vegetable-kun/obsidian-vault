## Ctrl + R##
> 反向搜索模式
> 回车直接执行/左右箭头修改

## sudo !!
补全命令sudo。

## alt + .
粘贴上一个命令最后一个参数

## cd -
在两个文件夹中跳转

## echo 'word' | sudo tee -a /file
写入文件 -a以追加形式。
# sudo bash -c 'commamd'

## 妙用大括号
# echo/touch file{1..5..2}.txt
{始..末..步长}
# rm *.{png,jpg,pdf}
=rm *.png *.jpg *,pdf

## Ctrl + U, Ctrl + Y
剪切光标前内容/粘贴

## Ctrl + fg + jobs
暂停进程+恢复+查看全部
