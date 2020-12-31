Although AARON can be stopped and restarted at any time (as long as it is 'sleeping'), AARON is designed to run continuously until all jobs are complete.
In this way, AARON can catch and address errors as soon as they occur.

As such, it is strongly suggested that you <b>run AARON using screen</b> or a similar utility (e.g. Tmux) to ensure that AARON does not terminate when you log off of the HPC cluster.

To start a detachable screen shell named NAME:

<code>screen -S NAME</code>

You would then run AARON within this screen:

<code>Aaron Exmaple1.in</code>

You can then 'detach' this screen with <kbd>ctrl</kbd> (or <kbd>cmd</kbd>) + <kbd>A</kbd> + <kbd>D</kbd>. This screen be be reattached via <code>screen -r NAME</code>. Once AARON is finished, simply 'exit' the screen.

Typically, you would launch one screen for each AARON job running:

<pre>
>$ screen -S Example1
>$ Aaron Exmaple1.in
<kbd>ctrl</kbd> + <kbd>A</kbd> + <kbd>D</kbd>
>$ screen -S Example2
>$ Aaron Exmaple2.in
...
</pre>
