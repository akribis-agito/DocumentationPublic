# Draw Control

**Overview:**

Draw Control runs block diagrams, called schemes, that you draw in PCSuite. PCSuite compiles each scheme to C and downloads it to the controller, which runs each scheme on its own axis. The axis prefix of a Draw Control keyword selects that axis's scheme: `ADrawConsole` belongs to the scheme on axis A.

Draw Control exists on the **AGM800** and **AGM800-EC** (Central-i masters, v5) only.

## Console mailbox

With a PCSuite version that supports **MessageToConsole**, the block prints a line in PCSuite's Draw Control log while its scheme is in Tune mode. Each scheme has one mailbox for these messages, made of two keywords:

| Keyword | Role |
|---|---|
| [DrawConsole](DrawConsole.md) | 0 when the mailbox is empty, otherwise the ID of the block whose message waits |
| [DrawConsData](DrawConsData.md) | The waiting message: [1] its message number, [2..6] up to five values |

1. **Sending.** When the block's Send input rises above 0, the block raises the scheme's message number. If `DrawConsole` reads 0, it writes the message into `DrawConsData`, then its own block ID into `DrawConsole`. If `DrawConsole` is not 0, the message is skipped: the mailbox holds one message and there is no queue.
2. **Reading.** PCSuite reads `DrawConsole` of every scheme in Tune mode. When it is not 0, PCSuite reads `DrawConsData`, prints the line in the block's colour, and writes 0 to `DrawConsole`, so the scheme can place its next message. When **Do not display scheme messages** is selected or statuses are disabled, PCSuite pauses polling and leaves any pending message in the mailbox.
3. **Clearing.** Loading a drawing, at power-on or after a download or an erase, empties the mailbox of every scheme and sets the message number back to 0. Neither keyword is saved to flash.

A gap in the message numbers in the log shows that messages were skipped while the mailbox was full.

## Controller mailbox

With a PCSuite version that supports **MessageToController**, the block asks the controller to run an assignment or a command when its Send input rises above 0, as if it were typed in the terminal: `ASpeed=5000`, `AStop` or `AProgRun[1],1`. Each scheme has one mailbox for these requests, made of three keywords:

| Keyword | Role |
|---|---|
| [DrawMsg](DrawMsg.md) | 0 when the mailbox is empty, otherwise the ID of the block whose request waits |
| [DrawMsgData](DrawMsgData.md) | The request: [1] the keyword's complex CAN code, [2] the value or argument, [3] the message type |
| [DrawMsgErrCnt](DrawMsgErrCnt.md) | How many of the scheme's requests were skipped, refused or failed |

1. **Sending.** If `DrawMsg` reads 0, the block writes the request into `DrawMsgData`, then its own block ID into `DrawMsg`. If `DrawMsg` is not 0, the request is skipped: the controller writes error `343` to [ErrLog](../07-status-and-faults/ErrLog.md) and adds 1 to `DrawMsgErrCnt`. The mailbox holds one request and there is no queue.
2. **Running.** The controller's main loop takes one waiting request per pass, from each scheme in turn, sets `DrawMsg` to 0 and runs the request as it runs a line of a user program. A request that is refused or fails writes its error code to ErrLog and adds 1 to `DrawMsgErrCnt`. No client gets a reply.
3. **Clearing.** Loading a drawing, at power-on or after a download or an erase, empties the mailbox of every scheme and sets `DrawMsgErrCnt` back to 0. None of the three keywords is saved to flash, and all three are read-only over the communication link.

## Product availability

On AGM800 or AGM800-EC firmware that predates the console mailbox, and on every other product, `DrawConsole` and `DrawConsData` are **absent**: reading or writing them by name returns the unknown-keyword error. PCSuite offers the MessageToConsole block only when the connected controller has `DrawConsole`.

In the same way, `DrawMsg`, `DrawMsgData` and `DrawMsgErrCnt` are **absent** on firmware that predates the controller mailbox and on every other product. PCSuite offers the MessageToController block only when the connected controller has `DrawMsg`.
