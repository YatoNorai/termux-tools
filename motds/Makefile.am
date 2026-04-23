# Copyright (C) 2022 Termux

# This file is part of termux-tools.

# termux-tools is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.

# termux-tools is distributed in the hope that it will be useful, but
# WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
# General Public License for more details.

# You should have received a copy of the GNU General Public License
# along with termux-tools.  If not, see
# <https://www.gnu.org/licenses/>.


# We have two variants of our motd message loaded by login script:
#   1. motd.sh: A dynamic motd that is executed with bash and echos a
#      motd message with escape sequences, optionally with a terminal logo.
#   2. motd: A static motd that is just read as is with cat and displayed.

# The motd-playstore is an additional motd that will only be displayed
# if the termux-app version is very old (like the version found on playstore)
sysconf_DATA = motd.sh motd motd-playstore

CLEANFILES = motd.sh motd


do_subst = sed -e "s%[@]TERMUX_PREFIX[@]%$(termux_prefix)%g"

define process-rule
$1: $1.in Makefile
	@echo "Creating $1"
	@$$(do_subst) < $(srcdir)/$1.in > $1
endef

$(eval $(call process-rule,motd.sh))


motd:
	@echo "Creating motd file"

	@echo "Welcome to Code on the Go Terminal!" > motd
	@echo "" >> motd
	@echo "Here's what you need to know:" >> motd
	@echo " - Type 'ls' to see files and folders" >> motd
	@echo " - Type 'pwd' to see where you are" >> motd
	@echo " - Type 'cd <folder>' to enter a folder" >> motd
	@echo " - Type 'cd ..' to go back one folder" >> motd
	@echo " - Type 'exit' to leave the terminal" >> motd
	@echo "" >> motd
	@echo "Need help with any command? Type 'man <command>' or '<command> --help'" >> motd
	@echo "" >> motd
	@echo "Working with packages:" >> motd
	@echo " - Search :  apt search <query>" >> motd
	@echo " - Install:  apt-get install <package>" >> motd
	@echo " - Upgrade:  apt-get update && apt-get upgrade" >> motd
	@echo "" >> motd
	@echo "Quick Tips:" >> motd
	@echo " - Use Tab to auto-complete commands and filenames" >> motd
	@echo " - Use Up/Down arrows to cycle through command history" >> motd
	@echo " - Press Ctrl+C to stop a running command" >> motd
	@echo " - Press Ctrl+L to clear the screen" >> motd
	@echo "" >> motd
	@echo "Learn more:" >> motd
	@echo " - Terminal basics:    https://ubuntu.com/tutorials/command-line-for-beginners" >> motd
	@echo " - Package management: https://help.ubuntu.com/community/AptGet/Howto" >> motd
	@echo "" >> motd
	@echo "Report issues at https://github.com/appdevforall/CodeOnTheGo/issues" >> motd
