# ST3MeetingsNotesWW1

28 May 2021

## Attendees

Eoin Whelan, Alena Trojakova, Roger Randriamampianina, Roel Stappers, Maria Derkova, Yelis Cengiz, Maria Diez, Zahra Sahlaoui, Katarina Catlosova, Suzana Panezic, Vivien Pourret

## Items for discussion

* frequent changes of BUFR template has happened recently (Swiss, Finish radiosondes) and they affects operational DA. We need a communication channel to share such information (GTS messages ?METNO? contains such information)
*TASK: Anyone who get information about WMO BUFR changes is kindly asked to contact Roger who will share this info with DA colleagues.*

* SYNOP
 Ireland: both TAC & BUFR processed by SAPP, TAC blacklisted, ECMWF blacklist is applied, ... local changes for in treatment of SYNOP surface pressure insted of geopotential (*TODO: Eoin could you summarize MF vs your treatment ... I was too slow to catch&write all details*)

 Assimilation of 10m wind over land required a careful data selection
 Roel briefly presented a summary of NETATMO DA at MetNO (a special subtype is assigned to NETATMO stations to allow VarBC for PMSL of NETATMO data only while keeping SYNOP data as anchor)

* TEMP
 high-resolution BUFR TEMP with drift information can be handled by BATOR since cy43t2 (ascent/descent tested&used in Ireland; LACE countries do not consider it yet, except a few studies in Slovakia; ascent used operationally in Spain and first studies with a sample of descent data but data arrive too late)
 Roger & Eoin could provide "a trick" for a proper handling of descent data
 vertical interpolation option (PBOBS_NEW/POBS ??) mentioned by Reima during ASW might worth our attention
 static BC for radiosonde (exists & is used in ARPEGE/IFS but it's not used at the moment in LAM)
 radiosonde descend correction developed by CHMI remote sensing team (Temperature bias in the upper part of the descent are large due to frictional heating (increase with fall speed). These data are currently excluded of the assimilation at ECMWF and DWD. However, a correction has been developed at CHMI showing good results. For radiosonde operated without a Pressure sensor, this temperature bias also has to negative impact on wind and relative humidity data. Radiosonde producers plan to implement software corrections in the future but it might take some time).

* PILOT 
 very few data in Europe

* EU WIND PROFILER
  CHMI: a local pre-selection is done and selected sites are assimilated operationally
  Pressure assignment for wind profilers: the standard procedure is that pressure is directly calculated in BATOR (bator_ecritures_mod.F90) from standard atmosphere as first guess is not available within BATOR. Florian Meier (ZAMG) prepared a new method (in the screening routine hretr_conf.F90 under option LPILOTLEVCALC=TRUE) where pressure is derived from height calling first PPMER routine to get pressure at station height and then applying barometric height equation to the different height levels using first guess profile up to 9000m. Above still standard atmosphere is used. The source code for cy43t2 is attached and it was also contributed to the cy48 common code.
* NETAMO & crowd source observations
 use of thinned or all observation with inflated sigma_o ?

* aircraft data
 Maria Diez raised a point that if both AMDAR and Mode-S are assimilated then thinning keeps both and we may end-up with two very close active observations. Vivien made a local modifications to prefer AMDAR with respect to Mode-S but this did not enter a common code.
 specific definition of observation errors for different subtypes of aircraft data should be available in BATOR since cy48
 VarBC for Mode-S EHS is being explored in Meteo France
 Mode-S EHS (processed by KNMI) are used in various countries (LACE assimilated both temperature & wind with the same sigma_o as AMDAR data; Ireland & Spain made a local changes in BATOR to use a specific sigma_o for EHS)
 TAMDAR ??
 VarBC for aircraft data (Magnus tested it and encountered issue with a growing VarBC file)
 Mode-S data involve a lot of observations, how to handle them ? Vivien was testing various approaches, e.g. to decrease of thinning distance to 8km which lead to many removed data or to increase of sigma_o as a function of number of data in the box.

* AOB
 *TASK: Collect "how to" & documentation.*
 *TASK: procedure to keep in touch ? We propose to use mails for the moment and SLACK as soon as possible.*
 *TASK: Maintain a list of contact points (meeting participants & other colleagues from ST3/ST4)*