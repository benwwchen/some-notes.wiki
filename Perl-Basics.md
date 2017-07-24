<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Perl Basics](#perl-basics)
  - [References](#references)
  - [语法注意事项](#%E8%AF%AD%E6%B3%95%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)
  - [数据类型](#%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B)
    - [Scalar](#scalar)
    - [Array](#array)
    - [Hash](#hash)
  - [控制语句](#%E6%8E%A7%E5%88%B6%E8%AF%AD%E5%8F%A5)
  - [文件读写](#%E6%96%87%E4%BB%B6%E8%AF%BB%E5%86%99)
  - [正则表达式](#%E6%AD%A3%E5%88%99%E8%A1%A8%E8%BE%BE%E5%BC%8F)
  - [按值/引用传递](#%E6%8C%89%E5%80%BC%E5%BC%95%E7%94%A8%E4%BC%A0%E9%80%92)
  - [一些酷/复杂例子](#%E4%B8%80%E4%BA%9B%E9%85%B7%E5%A4%8D%E6%9D%82%E4%BE%8B%E5%AD%90)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Perl Basics
## References
* [Perl的基本語法](http://ind.ntou.edu.tw/~dada/cgi/Perlsynx.htm)
* [10 minutes Perl tutorial for Java developer](http://www.programcreek.com/2012/09/10-minutes-perl-tutorial-for-java-developer/)

## 语法注意事项
* 单引号无法解析转义符和变量，会按原样输出，如：

```
$a = 10;
print "a = $a\n"; # a = 10
print 'a = $a\n'; # a = $a\n
```

* heredoc
* 

## 数据类型
### Scalar
标量，可表示字符、字符串、整数、浮点数。

```
my $x = "abc";
my $x = 123;
my $x = 4.56;
```

### Array
标量数组。

```
my @array;
my @array = qw(a b c d);
# 等价于：
my @array = ("a", "b", "c", "d");
$array[0] = "a";

# for loop:
for($i = 0; $i <= $#array; $i++) {
    print "$array[$i]\n";
}
$#array 表示最后一个元素的下标

# 排序：
foreach my $aScalar (@array){
	print $aScalar."\n";
}
```

### Hash
哈希表。

```
my %hash = ("i1"=>"aaa", "i2"=>"bbb");
# 等价于
my %hash = ("i1", "aaa", "i2", "bbb");

# 存取元素
$hash{'i1'} = "aaa";

# 其他使用
foreach $key (keys %hash) {
    print "$hash{$key}\n";
}
foreach $value (values $hash)
while(($key, $value) = each %hash)
```

## 控制语句
```
if(...) { ... } elsif(...) { ... } else { ... }

while(chomp($i=<STDIN>)) {
    next if ($i == 5); # 类似 continue
    last unless ($i > 10); # 类似 break
}

for(my $i = 0; $i < 10; $i++) { ... }
for $i (0..9) {Code Segment}

foreach my @aScalar (sort @anArray) { ... }
```

## 文件读写
```
#read from a file
my $file = "input.txt";
open(my $fh, "<", $file) or die "cannot open < $file!";
while ( my $aline = <$fh> ) {
	#chomp so no new line character
	chomp($aline);
	print $aline;
}
close $fh;
 
# write to a file
my $output = "output.txt";
open (my $fhOutput, ">", $output) or die("Error: Cannot open $output file!");
print $fhOutput "something";
close $fhOutput;
```

## 正则表达式
主要有两个用到正则表达式的函数：`m`和`s`

```
# 对$str匹配正则表达式，返回true或false
$str =~ m/program(creek|river)/
```


## 按值/引用传递
数组：

```
my @testArray = (1, 3, 2);
 
#In sub
sub processArrayByReference($) {
	my $arrayref = shift;
	my @array    = @$arrayref;
	#...
}
 
#In sub processarray:
sub processArrayByValue($){
	my @array = @_;
	#...
}
 
processArrayByValue(@testArray);
 
processArrayByReference( \@testArray );
```

哈希表：

```
sub printHash($) {
	my %hash = %{ shift() };
	for my $key ( sort keys %hash ) {
		my $value = $hash{$key};
		print "$key => $value\n";
	}
}
 
printHash(\%twoLettersCount);
```

## 一些酷/复杂例子

1. 遍历字符串的字符

```
my @lineCharArray = split('',$aline);
 
foreach my $character (@lineCharArray){
	print $character."\n";
}
```

2. 创建包含26个字母的数组

```
my @charArray = ('a'..'z' );
my @twoCharArray = ('aa'..'zz');
```