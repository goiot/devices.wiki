Very often a program using a device library will have code inside an infinite loop.
If you were to exit the program by sending a signal, the defer code wouldn't execute.

The proper way to deal with a such a situation is to add a signal handler. Note that a signal can be sent via different means. Here is a code example monitoring incoming signals and properly exiting the loop.

`go
package main

import (
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/goiot/devices/grove/accel3xdigital"
	"golang.org/x/exp/io/i2c"
)

func main() {
	accel, err := accel3xdigital.Open(&i2c.Devfs{
		Dev:  "/dev/i2c-1",
		Addr: accel3xdigital.Address,
	})
	if err != nil {
		panic(err)
	}

	// Enabling tap switches from 32 samples/second to 120
	err = accel.EnableTap()
	if err != nil {
		panic(err)
	}

	// channel to push to if we want to exit in a clean way
	quitQ := make(chan bool)

	// catch signals
	sigc := make(chan os.Signal, 1)
	signal.Notify(sigc,
		syscall.SIGHUP,
		syscall.SIGINT,
		syscall.SIGTERM,
		syscall.SIGQUIT)

	// monitor for signals in the background
	go func() {
		s := <-sigc
		fmt.Println("\nreceived signal:", s)
		quitQ <- true
	}()

	for {
		select {
		case <-quitQ:
			accel.Close()
			fmt.Println("Ciao! :)")
			os.Exit(0)
		case <-time.After(500 * time.Millisecond):
			accel.Update()
			fmt.Println(accel.State)
		}
	}

}
`