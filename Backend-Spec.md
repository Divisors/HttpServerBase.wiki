The key words "`MUST`", "`MUST NOT`", "`REQUIRED`", "`SHALL`", "`SHALL NOT`", "`SHOULD`", "`SHOULD NOT`", "`RECOMMENDED`",  "`MAY`", and "`OPTIONAL`" in this document are to be interpreted as described in
[RFC 2119](https://www.ietf.org/rfc/rfc2119).

------
### Table of Contents
- [Scope](#scope)
- [Definitons](#definitions)
- [Server](#server)
    - [User Agent Detection](#user-agent-detection)
    - [Resources](#resources)
    - [Cache Control](#cache-control)
        - [Etags](#etags)
    - [Encryption](#encryption)
    - [Compression](#compression)
- [Agents](#agents)
	- [Logging](#logging)
	- [Plugins](#plugins)
	- [Agent Groups](#agent Groups)
		- [Nesting](#nesting)
		- [Built-in Agent Groups](#built-in-agent-groups)
- [Permissions](#permissions)
	- [Entity specifiers](#entity-specifiers)
	- [Flat Notation](#flat-notation)
	- [PSN](#psn)
	- [Importance](#importance)

# Draft
This specification is a **DRAFT**, and should be treated as such.

# Scope
The scope of this document is to specify how the Project Cuttlefish serverside software should operate, for the purpose of creating tests. The scope of this document does NOT cover any frontend options, such as how the website should look, except as far as how it pertains to the server. For example, this document should not cover what the 'failed login attempt' message should look like, but it may cover what information may be presented in the message (whether it can say if the username is correct, but the password is wrong, or if it can just say that something is wrong), how the message be sent differently (if the actual text is different on user agents that the server recognizes to have ____ property), whether the response should be encrypted, etc.

# Definitions
Sensitive Information
: Sensitive information includes, but is not limited to personal information about user(s), esp. information that would allow an attacker to identify the user that generated it, student records, login and session information, or other information that should not be released.

------

# Server
The HTTP server will be able to process and respond to HTTP requests.

## User Agent Detection
Implementations MUST attempt to determine the `User-Agent` that the client is using to infer which features may be used. User agents for major web browsers and mobile devices should be detected, along with their capabilities. If the program encounters an unknown user agent for the first time, it MAY download software to run in the background on the user agent to detect and report its capabilities, which should be stored.

## Resources
A resource is a function to generate a request at a particular URL. Resources can be designated as either `static`, or `dynamic`. A static resource is generated from a file. Static resources may be cached for long periods of time, and do not change semantically. A static resource MAY be replaced by a semantically equivalent version of the same file at any time. For example, this feature may be used to 

## Cache Control
The server  SHOULD produce headers in HTTP responses to indicate how the response should be cached downstream. Implementations of this feature SHOULD use the `stale-while-revalidate` option as described in [RFC 5861](https://tools.ietf.org/html/rfc5861), unless the user agent is known not to support this option.

### Etags
Etags SHOULD be generated for all static resources. Etags SHOULD be generated with a fast hashing algorithm from different properties of the resource. String Etags MUST be generated from the source of the resource (optionally with other variables, such as bound URL). Weak Etags MUST NOT be generated from the source of the resource. Weak etags SHOULD be valid for all semantically equivalent resources for the same version of the website. For example, if resource A generates etag e(A). If A is compressed into A' (such as by removing all whitespace, esp. if it is a CSS file), e(A') should be equal to e(A). However, strong etag E(A') should NOT be equal to E(A).

If the website is updated,  strong and weak Etags MAY be change. If resource A is updated, e(A | 1) and E(A | 1) MAY NOT be equal to e(A | 2) and E(A | 2), even A is not changed. If resource A is semantically different upon updating, both the strong and weak Etags associated with it MUST be different.

All sensitive information MUST NOT be cached, and all HTTP responses containing such information MUST contain a header discouraging any and all caching. However, HTTP responses for resources that may coexist on a webpage MAY be cached downstream, as long as they do not contain any sensitive information themselves.

## Encryption
The HTTP server SHOULD support SSL (HTTPS). In addition, the program SHOULD have a module that supports the [ACME protocol](https://github.com/letsencrypt/acme-spec) for automated renewal of certificates. If ACME is supported, the program MUST alert the sysadmin that the option is available every time the a SSL certificate is updated manually.

Implementations MAY support CDNs, such as CloudFlare. If such services are supported, they MUST encrypt all data from the program and the CDN.

All sensitive information MUST be encrypted between the server to the client. In addition, all resources used on pages that may contain sensitive information MUST be similarly transported, to ensure that they are not compromised in a MITM attack.

## Compression
If a user agent declares support for HTTP compression, the server SHOULD respond with a compressed version of the response. If the user agent requests over an encrypted connection, even if it declares support for compression, the server MUST NOT respond with a compressed resource, to prevent [CRIME attacks](https://docs.google.com/presentation/d/11eBmGiHbYcHR9gL5nDyZChu_-lCa2GizeuOfaLU2HOU/view).

# Agents
Entities are objects that can be acted upon. Agents are objects that can act upon entities. Agents are entities, because an agent can attempt an action on another agent. An action is when an agent attempts to modify the state of the program in some method. An action is attempted, upon when it is either `SUCCESSFUL` or `REJECTED`.
## Logging
All attempted actions should be logged in a quickly-searchable format. Logs should include the agent that attempted the action, a timestamp of when the action was attempted, relevant information about the attempted action, and whether the action succeeded. Failed actions SHOULD be explicitly reported to whoever monitors the status of the software. Upon an action failing that is determined to be 'suspicious' MUST result in an explicit alert to the manager. For example, a student attempting to access a teacher page may not be a suspicious action, but a request to change a student's grades that has an appropriate session UUID for a teacher, but fails to offer a valid CSRF token is a suspicious action. In addition, an anonymous user (identified by a same anonymous session UUID or IP address) that makes frequent failed attempts to log in is a suspicious action.

## Plugins
All plugins are given one agent that is tied to that plugin, for the plugin to be able to do things. The permissions of a plugin can be configured by giving or restricting them on its agent.

## Agent Groups
Agent Groups are sets of agents that can be assigned permissions together. For example, there may exist an Agent Group 'students', which encompasses all students. The 'students' group can then be assigned permissions, which then reflect on all students.
Actions may be applied to Agent Groups, which will be applied to all members concurrently. The behavior is undefined if the action fails to be applied to certain members of the group. A different operation MAY be implemented that atomically, such that it only succeeds if it can be applied to ALL members of the group.

Note that Agent Groups are NOT agents; they are groups of agents. The difference is that, while they can be acted upon, there is no support for Agent Groups to act upon another entity.

### Nesting
Groups can and must be nested. An Agent Group MUST have one or more parent groups. By default, all agent groups MUST be part of the built-in group `all`.

### Built-in Agent Groups
Certain Agent Groups can be assigned permissions, but can not be deleted, and agents cannot be added to or removed from them, except by the rules. Certain permissions may not be changed on agents belonging to these groups.
<dl>
<dt><code>plugins</code></dt>
<dd>A group of all the Plugin Agents. Agents are automatically added to this group when their plugins are registered, and are automatically removed when they are disabled</dd>
<dt><code>users</code></dt>
<dd>A group of all users. </dd>
<dt><code>root</code></dt>
<dd>A group of built-in system services (e.g., activators, update engine, cache cleaners, off-process resource compressors, permission recalculators, etc.)</dd>
<dt><code>all</code></dt>
<dd>All agents.</dd>
</dl>

# Permissions
Permissions specify whether an attempted action is `REJECTED` for a certain action applied to a certain target. 

## Entity specifiers
To be not vague at all, prefixes are used to specify what entity is being referenced.
<dl>
  <dt>@(agent)</dt>
  <dd>
    To specify an agent by its name, prefix it with the '@' symbol. For example, to refer to the user <b>mailmindlin</b>, 
    one would type <code>@mailmindlin</code>.
  </dd>
  <dt>#[ID]</dt>
  <dd>
    If you somehow (magically) know what the Entity ID of the agent/entity that you want to refer to, you can use '#' as a 
    prefix. For example, to refer to Entity 314, you would use <code>#314</code>
  </dd>
  <dt>&gt;</dt>
  <dd>
    Specifies a child. Can be used as: <code>[GROUP]>[SELECTOR]</code>. Theoretically, you can use it to select a user 
    from a group (e.g., <code>.all>@mailmindlin</code>), although I can't figure out why you would want to do that 
    (<code>.all>@mailmindlin === @mailmindlin</code>), but you can use it to select subgroups: 
    (<code>.groupA>.groupB</code>). If the wildcard operator is used as the last selector, it is redundant (<code>.group>* == .group</code>).
  </dd>
  <dt>*</dt>
  <dd>
    Represents all the groups. 
  <dd>
</dl>

## Flat Notation
Flat notation is the simplest method of writing the permission relationships. In flat notation, permissions are written in the format:

    ":" <"ALLOW" | "REJECT"> <USER> <ACTION> [TARGET] ["default" | ("!important" [LEVEL])]

Groups are defined as:

    ":GROUP" <GROUPNAME>

Agents are declared to be in groups with:

    ":JOIN" <GROUPNAME> <USER>

For example:

    ALLOW @mailmindlin CREATE $classes.!ELEMENT

## PSN
In addition, they can be be written in PSN. PSN is a cross between CSS and JSON that is designed to be able to represent the permission structure better. Like CSS, PSN starts out with identifiers to specify agents.

**TODO FINISH**

## Importance
When permissions conflict, importance is calculated to determine which one 'overrides' the other. To calculate this, 