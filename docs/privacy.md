# Data privacy

IDSM service is operated and maintained by [ELIXIR CZ](https://www.elixir-czech.cz/).
See also the [respective terms of use for all ELIXIR CZ services](https://www.elixir-czech.cz/legal/terms-of-use).

For planning and scientific review purposes, ELIXIR CZ will keep records of service usage.
ELIXIR CZ may provide information about the total volume of usage of particular software
or databases to third-party organisations that supply the software or database contents.

Logs of usage may also be maintained for the purposes of monitoring and improving services,
and measuring the impact that these services have on our resources.

The logged information may include:

* timing information, including exact timestamps and service use duration
* network address (IP) used for communication with the service
* information provided by the user agent software, e.g. browser type and version
* content of queries submitted via the SPARQL interface

These logs will not be made available to third parties for any purpose.
We regard the nature of the communication carried out by any individual user as confidential,
and shall make every reasonable attempt to prevent breaches of that confidentiality.

The debug runs of the SPARQL GUI (the button with the bug below the run button) are an exception.
Their queries are not sent to the endpoint directly,
but to the [SPARQL Federated Query Debugger](https://github.com/iocbbioinf/sparql_debugger_server),
also operated by ELIXIR CZ, which runs in the [e-INFRA CZ](https://www.e-infra.cz/en) cloud.
The debugger sends the query to the endpoint, together with the queries of its SERVICE clauses to their respective endpoints.
It keeps the requests of all these calls, including the queries and the HTTP headers,
and their responses, including the results, so that they can be displayed.
It may also log the information listed above.
The debugger deletes the data of a debug run when the debugging is closed,
when another query is run in the same tab, or when the page is left, and otherwise within a day.
The data kept by the debugger are not protected against access by its other users,
so please do not debug queries whose content or results are confidential.

ELIXIR CZ does not accept any responsibility for the consequences of any breach
of the confidentiality of the ELIXIR CZ service by third parties who, by any means,
gain illegitimate access to the information.
