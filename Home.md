### Ngind
The main Ngin client is called ngind. Ngind is a multipurpose command line tool that runs a full Ngin node. It offers three interfaces:

- the [command line subcommands and options](./Command-Line-Options),
- a [JSON-RPC](./JSON-RPC) server, and
- an interactive [Javascript console](./JavaScript-Console).

__Platforms:__ Supported Platforms are Linux and Windows. In order to install Ngind, please visit our [Releases Page](https://github.com/NginProject/ngind/releases). Please consider reviewing our [Disclaimer Notice](./Disclaimer) before use.

__License:__ The Ngin Core Protocol licensed under the [GNU Lesser General Public License 3.0](https://www.gnu.org/licenses/lgpl.html). All frontend client software (under [cmd](https://github.com/NginProject/ngind/tree/master/cmd)) is licensed under the [GNU General Public License](https://www.gnu.org/copyleft/gpl.html).

By installing and running `ngind`, you can take part in the Ngin live network and
- mine ngin cashes
- transfer funds between addresses
- create contracts and send transactions
- explore block history
- and much, much more

#### Basic Use Case Documentation
- [Managing Accounts](./Managing-Accounts)
- [Mining](./mining)
- [Contracts and Transactions](./Contracts-and-Transactions)

#### Install dependencies and build
Building and testing ngind requires both Go >=**1.11** and a C compiler.

> [Installing Go Wiki page](./Installing-Go)

Get set up:
```bash
# Go get it! (get it? ;-)
go get github.com/NginProject/ngind/...

# Install binary 'ngind' to $GOPATH/bin:
# Note: You can run this command from $cwd.
# Note: Ensure $GOPATH/bin is added to your $PATH.
go install github.com/NginProject/ngind/cmd/ngind
# Or, install all executables, including ngind:
go install github.com/NginProject/ngind/cmd/...

# check it out!
ngind --help
```

#### Testing
See the [Testing Wiki page](./Testing) for information on unit, integration, and external tests.

#### Logging
Ngind outputs `stderr` to the console. Output from the console can be logged or redirected:
```
ngind 2>>ngind.log
```

Additionally, you may can use `--log-dir=PATH` to specify a directly in which ngind will write it's logs to a timestamped file.

You can also use `ngind attach` to begin a Javascript console session with an already-running instance of ngind; just use a second terminal.

#### Further
- If you're integrating another application or service with ngind:
    + [Management API](./Management-APIs)
    + [JSON-RPC](./JSON-RPC)
    + [Contracts and Transactions](https://github.com/ethereumproject/wiki/wiki/Contracts-and-Transactions)
- Interested in working with some associated packages?
    + [P2P](./Peer-To-Peer)

### Issues and Support

Please browse our [FAQ Wiki page](./FAQ) to see if there's already an answer to your question. If there isn't, please file an issue or get [in touch with us on Discord](https://discordapp.com/channels/443461070133133333/)

#### Reporting

Security issues are best to PM with devs on one of the Discord channels.

Non-sensitive bug reports are welcome on Github. Please always state the version (on master) or commit of your build (if on develop), give as much detail as possible about the situation and the anomaly that occurred. Provide logs or stacktrace if you can.
