*This project has been created as part of the 42 curriculum by mel-badd, hdazia, bael-bad.*

<div align="center">

# 💬 ft_irc (Internet Relay Chat Server)

**An IRC server written from scratch in C++98: one process, non-blocking sockets and `poll()`.**

![Language](https://img.shields.io/badge/language-C%2B%2B98-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-black?style=flat-square)
![Protocol](https://img.shields.io/badge/protocol-IRC%20(RFC%201459%20%2F%202812)-informational?style=flat-square)
![Bonus](https://img.shields.io/badge/bonus-bot-brightgreen?style=flat-square)
![Team](https://img.shields.io/badge/team-3%20people-orange?style=flat-square)

</div>

---

## Description

ft_irc is a project from the 42 school curriculum that involves building a functional Internet Relay Chat (IRC) server from scratch in C++98. The goal of this project is to understand the inner workings of an IRC server, handle many client connections at once with **I/O multiplexing**, and implement the core of the IRC protocol. Users can connect with a real IRC client, join channels, send private messages, and manage channels as operators.

### ✨ Features

| Area | What the server does |
|---|---|
| **Networking** | One `poll()` loop for every socket; all sockets are non-blocking (`fcntl(fd, F_SETFL, O_NONBLOCK)`); the process never forks |
| **Partial data** | Keeps a buffer for each client and runs a command only once its full `\r\n` line has arrived, so commands split across several packets still work |
| **Authentication** | `PASS`, then `NICK` and `USER`; the server sends the `001`–`004` welcome replies once all three are done |
| **Messaging** | `PRIVMSG` to a user or to every member of a channel |
| **Channels** | `JOIN`, with topic and member list (`331`/`332`, `353`, `366`) |
| **Operators** | `KICK`, `INVITE`, `TOPIC` and `MODE`, allowed only for channel operators (`@`) |
| **Errors** | Numeric replies such as `433` nick in use, `464` wrong password, `473` invite only, `482` not an operator |
| **Shutdown** | `SIGINT` / `SIGTERM` close every socket and free all memory; `SIGPIPE` is ignored |

### 🔧 Channel modes

| Mode | Effect |
|---|---|
| `+i` / `-i` | Invite-only channel |
| `+t` / `-t` | Only operators can change the topic |
| `+k <key>` / `-k` | Channel password |
| `+o <nick>` / `-o <nick>` | Give or take operator status |
| `+l <n>` / `-l` | Limit on the number of members |

### 🤖 Bonus: bot

`bot` connects to the server like a normal client and answers private messages:

| Command | Reply |
|---|---|
| `HELP` | Lists the commands |
| `MUSICS` · `MOVIE` · `GAME` | A random music, movie or game suggestion |
| `JOCK` | A joke |
| `SHUTDOWN` | The bot says goodbye and stops |

### 🧩 How it works

```
                    ┌─────────────────────── poll() ───────────────────────┐
                    │                                                      │
   new connection ──►  listening socket  ──► accept() ──► new Client + fd  │
                    │                                                      │
   data on a fd ────►  recv() ──► client buffer ──► split on "\r\n"        │
                    │                                  │                   │
                    │                                  ▼                   │
                    │                         Command dispatcher           │
                    │        PASS · NICK · USER · JOIN · PRIVMSG · KICK    │
                    │                 INVITE · TOPIC · MODE                │
                    │                                  │                   │
                    │                                  ▼                   │
                    │                send() replies to the client / channel│
                    └──────────────────────────────────────────────────────┘
```

| Folder | Contents |
|---|---|
| `Server/` | The `poll()` loop, accepting connections, reading and dispatching commands |
| `Server/Commands/` | One class per command: `PASS`, `NICK`, `USER`, `JOIN`, `PRIVMSG`, `KICK`, `INVITE`, `TOPIC`, `MODE` |
| `Client/` | Client state: fd, nickname, username, buffer, registration |
| `channel/` | Channel state: members, operators, topic, modes, key, limit, invite list |
| `helper_functions/` | Parsing and string helpers |
| `Bonus/` | The bot |

## Instructions

### Compilation

The project includes a `Makefile` to automate the compilation process. To compile the server, simply run:

```bash
make          # builds ircserv
make bonus    # builds bot
```

The code compiles with `c++ -Wall -Wextra -Werror -std=c++98`.

### Execution

The server requires a port number and a connection password to start. Run the following command:

```bash
./ircserv <port> <password>
```

**Example:**

```bash
./ircserv 6667 mypassword
```

### Connect to the Server

You can connect to the server using any standard IRC client, such as irssi, WeeChat, or Netcat.

```bash
irssi -c 127.0.0.1 -p 6667 -w mypassword
```

With `nc`, type the commands yourself, one per line:

```console
$ nc -C 127.0.0.1 6667
PASS mypassword
NICK alice
USER alice 0 * :Alice
:ft_irc.1337 001 alice :Welcome to the ft_irc Network alice!alice@localhost
JOIN #1337
:alice!alice@localhost JOIN #1337
PRIVMSG #1337 :salam a drari
```

To run the bot:

```bash
./bot 127.0.0.1 6667 mypassword
```

## Resources

The development of this project relied heavily on the official documentation for the IRC protocol alongside various networking resources:

*   [RFC 1459: Internet Relay Chat Protocol](https://datatracker.ietf.org/doc/html/rfc1459)
*   [RFC 2812: Internet Relay Chat: Client Protocol](https://datatracker.ietf.org/doc/html/rfc2812)
*   [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
*   **AI Usage:** AI was used to help grasp complex network programming paradigms (e.g. non-blocking I/O and multiplexing differences), assist in understanding the C++98 constraints, understand IRC message formats, and assist with boilerplate documentation formatting. It was not used to generate the core operational logic of the TCP server or the specific RFC command implementations.

## 👥 Team

| Login | GitHub |
|---|---|
| [**mel-badd**](https://profile.intra.42.fr/users/mel-badd) | [@Mohammed7964](https://github.com/Mohammed7964) |
| [**hdazia**](https://profile.intra.42.fr/users/hdazia) | [@HamzaDazIA](https://github.com/HamzaDazIA) |
| [**bael-bad**](https://profile.intra.42.fr/users/bael-bad) | [@Badr-baddi](https://github.com/Badr-baddi) |

---

<div align="center">

Made at **1337 Khouribga** 🇲🇦

</div>
