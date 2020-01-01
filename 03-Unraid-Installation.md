last edited: 01 JAN 2020 by @seanvree

## Add custom template repository

Go to the Docker tab and scroll down to the bottom of the page.

Add The template below in the `Template repositories box`

https://github.com/Monitorr/unraid-templates/tree/master/templates

Click `Save`

![](https://github.com/gilbN/Nostromo/blob/master/Server/Docker/monitorr/template%20repo.png)


## Add the container

At the bottom of the Docker tab page click on `Add Container` and select the Logarr template.

![](https://github.com/gilbN/Nostromo/blob/master/Server/Docker/monitorr/template.png)

* Set your `Host Port` (Has to be something else than 80 as unraid uses that)

* Set your `Host Path` for the configuration files.

Click `Apply`




### Unraid template:

```
<?xml version="1.0"?>
<Container version="2">
    <TemplateURL>https://raw.githubusercontent.com/Monitorr/unraid-templates/master/templates/logarr.xml</TemplateURL>
    <Name>Logarr</Name>
    <Repository>monitorr/logarr</Repository>
    <Registry>https://hub.docker.com/r/monitorr/logarr/</Registry>
    <Network>bridge</Network>
    <Privileged>false</Privileged>
    <Support>https://github.com/Monitorr/logarr/issues/</Support>
    <Project>https://github.com/Monitorr/logarr/</Project>
    <Overview>Self-hosted, single-page, log consolidation tool written in PHP&#xD;
  &#xD;
  [br][br]&#xD;
    </Overview>
    <Category>Tools</Category>
    <WebUI>http://[IP]:[PORT:80]</WebUI>
    <Icon>https://github.com/Monitorr/Logos/raw/master/logo_black_glow_text_logarr.png</Icon>
    <DonateText>Buy us a beer!</DonateText>
    <DonateLink>https://paypal.me/monitorrapp</DonateLink>
    <Description>Self-hosted, single-page, log consolidation tool written in PHP&#xD;
  &#xD;
  [br][br]&#xD;
    </Description>
    <Networking>
        <Mode>bridge</Mode>
        <Publish>
            <Port>
                <HostPort>80</HostPort>
                <ContainerPort>80</ContainerPort>
                <Protocol>tcp</Protocol>
            </Port>
        </Publish>
    </Networking>
    <Data>
        <Volume>
            <HostDir>/mnt/user/appdata/logarr</HostDir>
            <ContainerDir>/app</ContainerDir>
            <Mode>rw</Mode>
        </Volume>
    </Data>
    <Environment/>
    <Labels/>
    <Config Name="WebUI" Target="80" Default="80" Mode="tcp" Description="Container Port: 80" Type="Port" Display="always" Required="true" Mask="false">80</Config>
    <Config Name="Config" Target="/app" Default="/mnt/user/appdata/logarr" Mode="rw" Description="Container Path: /app" Type="Path" Display="always-hide" Required="true" Mask="false">/mnt/user/appdata/logarr</Config>
</Container>
```