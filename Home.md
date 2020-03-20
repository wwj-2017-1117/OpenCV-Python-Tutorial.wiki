Welcome to the OpenCV-Python-Tutorial wiki!
package main

import (
	"bufio"
	"fmt"
	"io/ioutil"
	"os"
)

// 疑问，在windows下读取，fileName 是相对目录？？
const fileName = "./iptables.md"

func func1() {
	//1. 打开文件
	file, err := os.Open(fileName)
	if err != nil {
		fmt.Println(err)
	}
	//2. 延迟关闭文件
	defer file.Close()

	//3. 一次性读取所有内容
	body, err := ioutil.ReadAll(file)
	if err != nil {
		fmt.Println(err)
	}

	fmt.Println(string(body))
}

func func2() {
	// 利用ioutil.ReadFile()方法来实现读取操作。
	body, err := ioutil.ReadFile(fileName)
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(string(body))
}

func func3() {
	//1. 打开文件
	file, err := os.Open(fileName)
	if err != nil {
		fmt.Println(err)
	}
	//2. 延迟关闭文件
	defer file.Close()

	// 3.获取文件的统计信息(statistics)
	if fi, err := file.Stat(); err == nil {
		fmt.Println(fi.Size())
		fmt.Println(fi.Name())
		fmt.Println(fi.IsDir())
		fmt.Println(fi.Mode())
		fmt.Println(fi.ModTime())
		fmt.Println(fi.Sys())
	}
}

func fun4() {
	//1. 打开文件
	file, err := os.Open(fileName)
	if err != nil {
		fmt.Println(err)
	}
	//2. 延迟关闭文件
	defer file.Close()

	//3. 创建一个新的 io.Reader，它实现了Read方法
	reader := bufio.NewReader(file)

	//4. 读取最多指定字节(1024个)的内容
	buf := make([]byte, 1024)
	_,err = reader.Read(buf)
	if err != nil {
		fmt.Println(err)
	}

	fmt.Println(string(buf))

}

func fun5()  {
	// Write()进行文件读写，注意:此时不能用os.Open()打开，而要用os.OpenFile()打开。os.Open()和os.OpenFile()两者区别
	os.OpenFile(fileName,os.O_RDWR|os.O_CREATE,0777)

}
func main() {
	func1()
	func2()
	func3()
}

