This page describes advanced configuration cases.

#### I am using TAXII Log Adapter together with Advanced Malware Protection for Endpoints (http://www.cisco.com/c/en/us/products/security/fireamp-endpoints) and Cognitive Threat Analytics (https://cognitive.cisco.com/). I have enabled DEMO events/incidents and I want to filter these out from the output provided by the CTA TAXII service.

Edit your XSL Stylesheet File

1. add the following function

        <xsl:function name="f:is-demo-incident">
            <xsl:param name="incident"/>
            <xsl:variable name="role" select="$incident/inc:Information_Source/sc:Role"/>
            <xsl:sequence select="$role='Demo'"/>
        </xsl:function>

2. add the following if-test to the existing Incident template

        <xsl:template match="s:Incident">
            <xsl:param name="customer"/>

            <xsl:if test="fn:not(f:is-demo-incident(.))">

                <xsl:apply-templates select="inc:Related_Indicators">
                    ...
                </xsl:apply-templates>

            </xsl:if>

        </xsl:template>
