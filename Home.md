Install commands:
sudo yum install nodejs npm
npm install --global sonos-cli


example extension_custom.conf / extensions_override_freepbx.conf:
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


*not sure if the belwo works or not:

[macro-hangupcall]
include => macro-hangupcall-custom
exten => s,1(start),GotoIf($["${USE_CONFIRMATION}"="" | "${RINGGROUP_INDEX}"="" | "${CHANNEL}"!="${UNIQCHAN}"]?theend)
exten => s,n,System(/etc/asterisk/agi/sonos_play.sh)
exten => s,n(delrgi),Noop(Deleting: RG/${RINGGROUP_INDEX}/${CHANNEL} ${DB_DELETE(RG/${RINGGROUP_INDEX}/${CHANNEL})})
exten => s,n(theend),ExecIf($["${ONETOUCH_RECFILE}"!="" & "${CDR(recordingfile)}"=""]?Set(CDR(recordingfile)=${ONETOUCH_RECFILE}))
exten => s,n,Hangup
exten => s,n,MacroExit()

;--== end of [macro-hangupcall] ==--;

[macro-dialout-trunk-predial-hook]
exten=> s,1,Noop(This macro will execute on all outbound calls)
exten=> s,2,System(/etc/asterisk/agi/sonos_pause.sh)