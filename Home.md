Install commands:
sudo yum install nodejs npm
npm install --global sonos-cli


example extension_custom.conf / extensions_override_freepbx.conf:

[i need to look this up]
;;this will run the script on call hangup
exten => 5555555555,1,Set(__FROM_DID=${EXTEN})
exten => 5555555555,n,System(/etc/asterisk/agi/sonos_pause.sh)
same => n,Set(CHANNEL(hangup_handler_push)=hdlr1,s,1);
same => n,Set(CHANNEL(handup_handler_pop)=)
exten => 5555555555,n,Gosub(app-blacklist-check,s,1())
exten => 5555555555,n,Set(CDR(did)=${FROM_DID})
exten => 5555555555,n,ExecIf($[ "${CALLERID(name)}" = "" ] ?Set(CALLERID(name)=${CALLERID(num)}))
exten => 5555555555,n,Set(CHANNEL(musicclass)=default)
exten => 5555555555,n,Set(__MOHCLASS=default)
exten => 5555555555,n,Set(__CALLINGPRES_SV=${CALLERPRES()})
exten => 5555555555,n,Set(CALLERPRES()=allowed_not_screened)
exten => 5555555555,n(dest-ext),Goto(ext-group,1,1)

[hdlr1]
exten =>s,1,System(/etc/asterisk/agi/sonos_play.sh)
same => n,Return()


[macro-dialout-trunk-predial-hook]
;;this will run on all outbound calls
exten=> s,1,Noop(This macro will execute on all outbound calls)
exten=> s,2,System(/etc/asterisk/agi/sonos_pause.sh)

[from-pstn-custom]
;;this will run on all incoming calls
exten=> s,1,Noop(This macro will execute on all inbound calls)
exten =>_X.,1,AGI(/etc/asterisk/agi/sonos_play.sh)
