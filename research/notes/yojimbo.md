# Network impairments

[yojimbo · source/yojimbo_network_simulator.cpp](https://github.com/mas-bandwidth/yojimbo/blob/15dd2488d17ff21d0b6d5c1579485ae80aa63b07/source/yojimbo_network_simulator.cpp)

The network simulator stores latency and jitter in milliseconds, converts delay to seconds and applies loss and duplication separately.

## Application

Vary delivery, order, loss and duplication independently from simulation timing. A stable local render does not establish remote agreement.
