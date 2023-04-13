Frequently Requested Troubleshooting

## Why my node sends lots of messages every time I deploy?

The `Firebase IN` node sends a payload each time the node is instantiated.

The number of messages sent depends on the desired listener, the `value` listener sends only one payload while the `Child Added` listener sends one payload per existing child.

To avoid receiving a payload each time you deploy, change the Node-RED deployment mode to `Modified Nodes`. Indeed, the first two options act as a restart of all the nodes on flow(s), therefore re-instantiating the nodes.
