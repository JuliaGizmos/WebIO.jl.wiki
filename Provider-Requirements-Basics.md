WebIO just needs (examples from blink):
julia side:
to load WebIO's js into the page when displaying a widget/ui:
https://github.com/JuliaGizmos/WebIO.jl/blob/master/src/providers/blink_setup.jl#L8-L11

A way to send messages from julia->js: https://github.com/JuliaGizmos/WebIO.jl/blob/master/src/providers/blink_setup.jl#L13-L16
https://github.com/JuliaGizmos/WebIO.jl/blob/master/src/providers/blink_setup.jl#L25-L27

js side:
a callback to send webio messages received to webio handlers: https://github.com/JuliaGizmos/WebIO.jl/blob/master/assets/providers/blink_setup.js#L11-L13

a way to send messages to julia: https://github.com/JuliaGizmos/WebIO.jl/blob/master/assets/providers/blink_setup.js#L4

a test that communication is ready: https://github.com/JuliaGizmos/WebIO.jl/blob/master/assets/providers/blink_setup.js#L2