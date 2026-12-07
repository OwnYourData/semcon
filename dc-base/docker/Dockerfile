# Basis per Digest gepinnt, nicht per beweglichem Tag (CC-ADR 0015).
# Der Digest ist der Index der Multi-Arch-Liste, aus der Registry gelesen
# am 07.12.2026 fuer 'ruby:3.3.14-bookworm'. Er wird beim bewussten Anheben
# der Basis ausgetauscht, in einem eigenen Commit.
# 3.3.14 schliesst CVE-2026-132825 und sechs weitere Speicherfehler in Regexp
# und String-Gross/Kleinschreibung (Ruby-Advisory 18.11.2026). Ausdruecklich
# '-bookworm': der Tag ohne Suffix folgt der jeweils aktuellen Debian-Version;
# ein Wechsel auf trixie benennt Pakete um (libpng16-16 u. a.), die die
# abgeleiteten Images per apt nachinstallieren, und gehoert nicht in einen
# Sicherheits-Patch.
FROM ruby:3.3.14-bookworm@sha256:ee10e54a2f6f8c726fc9bcccd1a1fc130117533a9442618c9ac7c2b753d58a9a
LABEL org.opencontainers.image.authors="Christoph Fabianek <christoph@ownyourdata.eu>"
WORKDIR /usr/src/app
# WORKDIR setzt keine gleichnamige Variable. Hier stand deshalb jahrelang
# 'ENV RAILS_ROOT $WORKDIR' - und damit RAILS_ROOT auf den leeren String,
# weshalb das mkdir darunter /tmp/pids anlegte statt tmp/pids im
# Anwendungsverzeichnis. Aufgefallen ist es nie, weil niemand RAILS_ROOT
# sonst liest und Rails sein tmp/ beim Start selbst anlegt.
ENV RAILS_ROOT=/usr/src/app
RUN mkdir -p $RAILS_ROOT/tmp/pids && \
	apt-get update && \
	apt-get install -y --no-install-recommends \
  		libsodium-dev \
		build-essential && \
	rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Gemfile.lock muss mit in den Kontext, sonst loest 'bundle install' im Image
# frisch auf und die Sperrdatei im Repo waere wirkungslos. Ziel ausgeschrieben:
# $WORKDIR ist keine Variable, die die WORKDIR-Anweisung setzt, sondern leer.
COPY Gemfile Gemfile.extend Gemfile.lock ./

# Kein 'bundle update' (CC-ADR 0015): ein Bau installiert, was in Gemfile.lock
# steht, und hebt nichts an. Ein Versionssprung ist eine Aenderung am
# Quellstand und gehoert in einen Commit, nicht in einen Bau.
RUN git config --global url."https://".insteadOf git:// && \
	bundle install
COPY . .

# rake app:update:bin ist hier bewusst nicht mehr aufgerufen: Rails 7.2
# kennt die Task nicht mehr (framework.rake hat nur noch app:template und
# app:templates:copy), und die Binstubs in bin/ liegen ohnehin im Repo.
RUN ln -s $PWD/script/init.sh /bin/init.sh

CMD ["./script/init.sh"]

EXPOSE 3000
