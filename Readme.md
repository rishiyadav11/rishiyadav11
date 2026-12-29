<img src="hero.svg" width="100%" alt="Rishi Yadav, drawn as a contribution graph, with a boot log of work history">

<pre>
RISHI(1)                    User Commands                    RISHI(1)

<b>NAME</b>
    rishi - full-stack engineer

<b>SYNOPSIS</b>
    rishi [--remote] [--full-stack | --founding-engineer] <i>problem</i>

<b>DESCRIPTION</b>
    Takes a problem, returns something running in production.
    Mostly TypeScript, Next.js and Postgres.
    Also runs <a href="https://revonixlabs.in">Revonix Labs</a>: AI and coding labs inside schools.

<b>COMMANDS</b>
    <a href="https://github.com/rishiyadav11/device-tracker">device-tracker</a>
        Browsers can't report location in the background, so
        Windows PCs run a PowerShell agent that reports every
        2 minutes. One command enrolls a PC with its own secret.

    chatvion  (private)
        WhatsApp campaigns. Sends go through a BullMQ queue;
        Meta's webhooks write delivery and read status back
        to Postgres.

    <a href="https://repair.happylaptops.in">happylaptops-repair</a>
        "Is my laptop ready?" used to be a phone call. Now it's
        a ticket number and a status page.

    <a href="https://github.com/rishiyadav11/chattrix">chattrix</a>
        One-to-one and group chat over Socket.IO, JWT, MongoDB.

<b>EXIT STATUS</b>
    0   shipped
    1   still debugging

<b>BUGS</b>
    device-tracker can't follow a phone while its tab is closed.
    Browsers don't allow it. Not fixing that one.

<b>SEE ALSO</b>
    <a href="https://rishiyadav.space">rishiyadav.space</a>(7), <a href="https://linkedin.com/in/rishiyadav11">linkedin</a>(1), <a href="https://x.com/RishiYadav5911">x</a>(1)
</pre>
