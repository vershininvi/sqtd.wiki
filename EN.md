# Introduction

Sqtd package is designed to limit internet traffic users, accessing the Internet through a proxy server squid (www.squid-cache.org). The package contains an executable file sqtd service and client executable sqtc. The client and service communicate over a socket.
# Installation

Getting the source The package is distributed in source code . Source code is available via the git repository. Access to the source code can be obtained as described in section "Source"
Installing the package

The procedure for installing from source is specified in the INSTALL file distribution. For users distro Gentoo (www.gentoo.org) the ebuild file provided .
Setting
## Setting up samba

sqtd uses information about users and groups of the system using Name Service Switch library. Full list of users and groups available sqtd, can be obtained using getent group and getent passwd respectively.

This manual is not a guide for setting up samba. Detailed guidelines for setting up samba located on http://www.samba.org/. These instructions assume that the package samba is configured as a domain member for MS Active Directory (www.microsoft.com).

It is assumed that the domain user in the output of getent passwd looks like Domain\username, where Domain - the domain name , username - user name, and \ - separator of system domain and user name.
## Setting up squid proxy server

sqtd uses the standard squid log typ. To write a logins into access.log, you must configure the authentication scheme squid. This manual is not a guide for setting up squid. Guidelines for setting up squid are on http://www.squid-cache.org/. These instructions assume that the squid is configured for ntlm authorization in MS Active Directory. In the example configuration squid are just lines relating to the misuse setting sqtd

squid.conf

 ...
 auth_param ntlm program / usr / bin / ntlm_auth - helper-protocol = squid-2.5-ntlmssp
 auth_param ntlm children 200
 auth_param ntlm keep_alive on
 ...

 external_acl_type SQTD_ACL_TYPE ttl = 30 negative_ttl = 30 %LOGIN / usr / sbin / sqtc-l
 acl SQTD) _ACL external SQTD_ACL_TYPE
 http_access allow SQTD_ACL
 ...

In the first group of lines configured authentication scheme ntlm. Since sqtd will check the user to belong to one group or another , you can not specify a domain group,allowed access to( the require-membership-of option).

In the second group of lines there are external access list type is configured ( SQTD_ACL_TYPE), the SQTD_ACL access_list. The http_access line allow user from SQTD_ACL to obtain Internet. The ttl = 30 and negative_ttl = 30 define the caching time negative and a positive response. We wish to put user login to the standard input, and the sqtc itself is located in the /usr/sbin . Y can obtain full path to the utility using the which sqtc or whereis sqtc command. If you specify the -l (--light-mode), sqtc will return a positive response on connection failure, for example if the sqtd not running.
## Setting sqtd

The default sqtd configuration file sqtd is /etc/sqtd/sqtd.conf:

CheckInterval 300

DebugLevel 2

AccessLogFile /var/log/squid/access.log

LogFile / var / log / sqtd.log

PidFile / var / lib / sqtd / sqtd.pid

SockFile / var / lib / sqtd / sqtd.sock

SockUser root

SockGroup squid

SockMod 770

SystemDomainDelimiter \

SquidDomainDelimiter \\


limit g: DOMAIN\proxy_20M: h: 20000

limit g: DOMAIN\proxy_20M: d: 100M

limit g: DOMAIN\proxy_20M: m: 1G

So sqtd whill test squid access.log file each 300 seconds (CheckInterval 300 ), whith the maximum level of sqtd debugging messages (DebugLevel? 2). The AccessLogFile, LogFile, PidFile and SockFile configures the path to the sqtd log file, squid access.log file, process ID file and sqtd socket respectively.

You can specify SockUser, SockGroup, and SockMod for socket file.

You can specify SystemDomainDelimiter (from getent passwd) and SquidDomainDelimiter (from access.log file) if there are different.

There a 3 restrictions defined. Each restriction line consists 4 fields, separated by a :. The first field specifies the type of limitation, and can be set to g ( group) or u ( user ) . The second field is group or user name. The third field is used to specify the restriction`s interval (h - hour , d- day , m - month) . The last field is used to specify the amount of traffic (in bytes , megabytes or gigabytes ). In this configuration for a group DOMAIN \ proxy_20M exposed limitations 20,000 bytes per hour , 100M per day, and 1 gigabytes for a month.
# Testing configuration

For testing purposes you can set DebugLevel 2 and start sqtd with -n option. You can use the sqtc -i for testing socket connection. You must change domain delimiters in sqtd.conf if "traf" (from access.log) and "limits" (from getent passwd) command show it different. 
