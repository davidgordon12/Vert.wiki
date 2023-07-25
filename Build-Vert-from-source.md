# Building Vert from Source

## Prerequisites
 - Node
 - Rust & cargo
 - Git (Optional)


To begin building Vert, ensure you have cargo installed on your machine. Get it <a href="https://www.rust-lang.org/tools/install">here</a>. <br />

Before you can compile, you'll also need to have tauri installed via cargo. This can be done by using cargo in the command line with 
```cargo install create-tauri-app --locked``` <br /> See more <a href="https://tauri.app/v1/guides/getting-started/setup/">here</a>.

## Clone the repo

Clone the repository or download the ZIP from the <a href="https://github.com/davidgordon12/Vert/tree/master">repository page</a>. <br />
```git clone https://github.com/davidgordon12/Vert.git```

## Building

In a terminal, cd into Vert. Run ```npm i``` to download the node modules, followed by ```npm run tauri dev``` to begin running Vert. Optionally, Vert can be run in the browser with ```npm run dev``` with the purpose of front-end development.

