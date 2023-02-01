# Background

[r/place](https://en.wikipedia.org/wiki/R/place) was a Reddit event (which can still be seen at [r/place](https://reddit.com/r/place)) in which all users shared one large canvas. Each user could place a tile (one pixel) once every 5-20 mins. The final piece is intricately detailed down to every pixel since that's all users could do. It can be found at r/place, though **warning**: it was made by random people of Reddit, so some of it is bound to be inappropriate.

# The Idea

Let's make it! 

## Challenges and Technologies

| Challenge  | Explanation | Possible technologies |
| :-------:  | :---------- | :-------------------- |
| Networking | Simple HTTP probably wouldn't be enough since there needs to be a constant relay of information back to the client. | Sockets (TCP/UDP), HTTP, API |
| Frontend   | How should it be displayed? The r/place was on a web browser, though I'm not sure if it was HTML or just a `<canvas>`. Since it's entirely grid-based, it could even be done entirely in the terminal. | [Electron](https://www.electronjs.org/), [Wails](https://wails.go), [Bubble tea](https://github.com/charmbracelet/bubbletea) |
| Authentication | Should there even be any? Perhaps it should be locked per IP? | 


## Personal Preference

These are just things that I'd like to do, but they are in no way requirements for this project. If you like the project a lot and want to do it but in your own way, go for it!

+ Language: Go -- It's got such great support for concurrency. In this project, the user will receive updates from the server about changes in the play field. Go's channels and goroutines work perfectly for this.
+ Frontend: -- Bubble tea (referenced above) is a Go library to create very pretty terminal applications. I think it would be awesome to use it here. Alternatively, as a web frontend, I'm pretty bored with websites, but HTML/CSS/Vue/etc. are so great to use. I think Wails (also referenced above) could be awesome here. It's like Electron in that the display is just a wrapper for a website, but it uses Go in the backend instead of Node.js. The "Hello World" application compiles down to 8MB (as opposed to Electron's 80MB+)
+ Backend architecture -- I'd love to use microservices. They're getting more and more popular (especially with Saas companies), and I also like the theory behind them. For example, it'd be nice to have one solution which just updates the canvas, another which broadcasts to everyone currently connected, and perhaps even one more which handles the initial connection (adding the user to a list of users, sending them the entire canvas, etc.).

# Team Members

+ Caleb Hunt
+ Jared Canizales
+ Justin Lapicola
+ Drew Bonnett

# Org Chart

# Status Reports
