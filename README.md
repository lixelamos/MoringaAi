🧠 Beginner’s Toolkit with GenAI
“Getting Started with Go: Build a Simple HTTP Server”
1. 🎯 Title & Objective
Technology Chosen: Go (Golang)
Why Go?: It's a compiled, statically typed language with built-in concurrency and simplicity — perfect for backend web servers.
Goal: Build and run a simple HTTP server in Go that responds with "Hello, Moringa!"

2. ⚡ Quick Summary of Go
What is Go?
Go is an open-source programming language developed by Google. It is known for its simplicity, performance, and concurrency support.

Where is it used?
Used in backend systems, microservices, DevOps tools (like Docker & Kubernetes), and scalable web servers.

Real-world example:
Docker and Kubernetes are both written in Go.

3. 💻 System Requirements
OS: Linux / macOS / Windows

Editor: VS Code (recommended)

Dependencies:

Go (version ≥ 1.20)

Git (for cloning repos if needed)

Terminal/Command Prompt

4. 🛠 Installation & Setup Instructions
Install Go

macOS (with Homebrew):

brew install go
Ubuntu/Debian:


sudo apt update
sudo apt install golang
Windows: Download installer from https://go.dev/dl

Verify Installation

go version
Create Your Project


mkdir go-http-server
cd go-http-server
Create main.go


go run main.go
5.  Minimal Working Example
Code: See main.go above
What it does: Starts a server on port 8080, and returns "Hello, Moringa!" when accessed via browser or curl
Expected Output:


Server running at http://localhost:8080
Browser:

http://localhost:8080 → Hello, Moringa!
6. 🤖 AI Prompt Journal
Prompt Used	AI's Help	Evaluation
“How to install Go and build a simple HTTP server?”	Helped generate setup steps and example	Very helpful
“Explain http.ListenAndServe in Go”	Clarified syntax and error handling	Helpful
“Common errors in Go HTTP server?”	Provided prevention tips (e.g., port in use)	Useful

7.  Common Issues & Fixes
Port already in use

Fix: Change the port from :8080 to :3000 or any free port

Permission denied on Linux

Fix: Use sudo if necessary or ensure port is > 1024

Go not found

Fix: Add Go to PATH:


export PATH=$PATH:/usr/local/go/bin
8. 📚 References
Official Go Docs

Go by Example

Moringa AI Platform

Go HTTP Server Tutorial

🧪 README.md (for GitHub Repo)

# Simple HTTP Server in Go

This is a minimal HTTP server written in Go for the Moringa AI Capstone project.

## Setup

1. Install Go from https://go.dev/dl
2. Clone or download this repo
3. Run:

go run main.go
Visit http://localhost:8080 in your browser.



