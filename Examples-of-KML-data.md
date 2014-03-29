## Example of a point list.

```
<Document>
    <name>any.kml</name>
    <open>1</open>
    <Style id="styleDocument">
        <LabelStyle>
            <color>ff0000cc</color>
        </LabelStyle>
    </Style>
    <Placemark>
        <name><![CDATA[Клиника естественного оздоровления "Кивач"]]></name>
        <description><![CDATA[
<div class="info"><a href="http://www.ticrk.ru/ru/rests/6535.html" target="_blank">Подробнее</a></div> ]]></description>
        <ExtendedData>
            <Data name="url">
                <value><![CDATA[http://www.ticrk.ru/ru/rests/6535.html]]></value>
            </Data>
        </ExtendedData>
        <Point>
            <coordinates>34.0041,62.1233,0.0</coordinates>
        </Point>
    </Placemark>
    <Placemark>
        <name><![CDATA[Санаторий "Дворцы"]]></name>
        <description><![CDATA[
<div class="info"><a href="http://www.ticrk.ru/ru/rests/6572.html" target="_blank">Подробнее</a></div> ]]></description>
        <ExtendedData>
            <Data name="url">
                <value><![CDATA[http://www.ticrk.ru/ru/rests/6572.html]]></value>
            </Data>
        </ExtendedData>
        <Point>
            <coordinates>33.9008,62.1533,0.0</coordinates>
        </Point>
    </Placemark>
...
</Document>
```

## Example of a track.

```
<Document>
   <name>tr_private.kml</name>
   <open>1</open>
   <Style id="styleDocument">
       <LabelStyle>
           <color>ff0000cc</color>
       </LabelStyle>
   </Style>
   <Placemark>
       <name>qwe</name>
       <description><![CDATA[QWE POI]]></description>
       <ExtendedData>
           <Data name="url">
               <value>http://example.com</value>
           </Data>
           <Data name="audio">
               <value>http://example.com/1.mp3</value>
           </Data>
           <Data name="description">
               <value>QWE POI</value>
           </Data>
       </ExtendedData>
       <Point>
           <coordinates>61,34,0.0</coordinates>
       </Point>
    </Placemark>
</Document>
```
