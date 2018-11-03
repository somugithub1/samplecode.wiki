Welcome to the samplecode wiki!
esi sample code

<esi:vars>$(HTTP_HOST)</esi:vars>
<esi:choose>
<esi:when test="$(HTTP_HOST)=='localhost'">
its tested

</esi:when>

<esi:when test="$(HTTP_HOST)=='preview.playground.ets'">
ilocahost

</esi:when>
</esi:choose> 