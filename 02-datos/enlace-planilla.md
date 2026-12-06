# Planilla de asistencia

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):**
  https://docs.google.com/spreadsheets/d/1EyvlpW4R2dSM4VAOTRak48PFG4tN8ko5shkmKR1GX1E/edit?usp=sharing
- **Archivo subido:** `02-datos/planilla.xlsx`

## Hojas incluidas
1. Datos
2. Clasificación
3. Resumen del curso
4. Plan de contactos

## Fórmulas principales utilizadas
-=Datos!A2

=Datos!B2+Datos!C2

=(20-B2)/20

=IF(C2>=0.9,"Sin alerta",IF(C2>=0.8,"Seguimiento","Intervención"))

=IF(Datos!D2>=5,"SI","")

=Datos!E2

=AVERAGE('Clasificación'!C2:C29)

=COUNTIF('Clasificación'!D2:D29,"Sin alerta")

=COUNTIF('Clasificación'!D2:D29,"Seguimiento")

=COUNTIF('Clasificación'!D2:D29,"Intervención")

=SUM(Datos!B2:B29)

=SUM(Datos!C2:C29)

=COUNTIF('Clasificación'!E2:E29,"SI")

=COUNTIFS('Clasificación'!D2:D29,"Seguimiento",'Clasificación'!F2:F29,"No")+COUNTIFS('Clasificación'!D2:D29,"Intervención",'Clasificación'!F2:F29,"No")

=IF(D2="","",IF(D2="Intervención","1-ALTA","2-ALTA"))

=IF(D2="","","PRECEPTOR/A")

=IF(D2="","",IF(D2="INTERVENVIÓN",DATE(2026,12,9),DATE(2026,12,16)))

=SORT(FILTER('Clasificación'!A2:F29,('Clasificación'!D2:D29<>"Sin alerta")*('Clasificación'!F2:F29="No")),4,TRUE)
-

## Gráfico
Qué muestra: Concepto 	Formula
Asistencia Promedio	87%
Sin Alerta	16
Seguimiento 	7
Intervención	5
Ausencias Justificadas	30
Ausencias Injustificadas	45
Con alerta de puntualidad	4
Seguimiento/intervencion/sin contacto	8
