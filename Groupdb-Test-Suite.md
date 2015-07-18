# Groupdb Test Suite
This is a test program that demonstrates the functionality of the package `github.com/maxymania/go-nntp-backends/groupdb`, showing wether it works or not.

This package was made to ensure, that the `lldb` backend doesn't malfunctions. It can be adapted to test other backends as well.

#Source code

```go
package main

import "github.com/maxymania/go-nntp-backends/groupdb"
import _ "github.com/maxymania/go-nntp-backends/groupdb/lldb"
import "os"
import "fmt"

var df groupdb.DayID = 1000

func getDay() groupdb.DayID { return df }

func main() {
	os.Remove("test")
	db,e := groupdb.Open("lldb",&groupdb.Options{
		getDay,
		"test",
	})
	if e!=nil { fmt.Println(e); return }
	ga := make([]string,100)
	gc := make(chan groupdb.GroupMeta,100)
	for i := 0 ; i<3; i++ {
		gn := fmt.Sprintf("alt.groupno%dgp.dsicus",i)
		// db.AddGroup(gn,"This is "+gn+", ok?",'y')
		gc <- groupdb.GroupMeta{gn,"This is "+gn+", ok?",'y'}
		ga[i] = gn
	}
	close(gc)
	db.AddGroups(gc)
	fmt.Println("------------------------------")
	ga = []string{"alt.groupno0gp.dsicus"}
	for j := 0 ; j<10; j++ {
		db.Erase(df-3)
		for i := 0 ; i<10; i++ {
			db.Numberate(ga,fmt.Sprintf("<101901839089%d@test.a3876863.b34342.mensa.de>",i))
		}
		df++
	}
	ptr := new(groupdb.Group)
	db.Groups("alt.gr",ptr,func(){
		fmt.Println(ptr)
	})
	db.Erase(1005)
	db.Groups("alt.gr",ptr,func(){
		fmt.Println(ptr)
	})
}
```

Also, see here: https://gist.github.com/maxymania/92b44f1ec600f4c6dfb8