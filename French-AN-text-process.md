- via: [`dev-propose`](https://github.com/spin-log/dev-propose/wiki/French-AN-text-process/)

- XML via: http://data.assemblee-nationale.fr/travaux-parlementaires/debats (etc.)

- only the votes seem to have been updated with data for 2018 (no _séances/questions publiques_)
  - `spin`⠶`m`⠶`comp`⠶`cyl`⠶`poll`⠶`fr`⠶`an`⠶`votes`

```sh
cat Scrutins_XIV.xml | tr '<' '\n' | grep 'date' | grep 2018 |\
 sort | uniq | cut -d\> -f 2
```

```
2018-01-18
2018-01-22
2018-01-23
2018-01-24
2018-01-25
2018-01-30
2018-01-31
2018-02-01
2018-02-06
2018-02-07
```

- the tree for séances looks like:

  ```xml
  <syceronBrut>
    <CompteRendu>
      <Metadonnees>
      <Contenu>
    </CompteRendu>
    ...
  </syceronBrut>
  ```

  with each (of a total of 1213) `CompteRendu` node having subnodes:

  ```xml
  <Metadonnees>
    <DateSeance>
    <DateSeance_jour>
    <NumSeanceJour>
    <NumSeance>
    <TypeAssemblee>
    <Legislature>
    <Session>
    <Nom_fichier_JO>
    <Validite>
    <Etat>
    <Diffusion>
    <Version>
    <Environnement>
    <horaire_GMT>
    <Heure_generation>
    <Sommaire>
      <PresidentSeance>
      <Sommaire1>
        <TitreStruct>
          <Intitule>
        </TitreStruct>
        <Sommaire2>
          <Sommaire3>
            <TitreStruct>
              <Intitule>
            </TitreStruct>
            <Para>
              {...}
            </Para>
            <Para>
              {...}
            </Para>
            {...}
          </Sommaire3>
          <Sommaire3>
            {...}
          </Sommaire3>
          {...}
        </Sommaire2>
      </Sommaire1>
      <Sommaire1>
        <TitreStruct>
      </Sommaire1>
    </Sommaire>
  </Metadonnees>
  <Contenu>
    <Quantiemes>
      <Journee>
      <Session>
    </Quantiemes>
    <ouverture_seance>
      <ORATEURS>
      <texte>
      <paragraphe>
        {...}
      </paragraphe>
      <paragraphe>
        {...}
      </paragraphe>
    </ouverture_seance>
    <Point>
      <ORATEURS>
      <texte>
      <Point>
        {...}
      </Point>
    </Point>
    <fin_seance>
      <Point>
        {...}
      </Point>
    </fin_seance>
  </Contenu>
  ```

  (with `Point` being nested recursively if I'm reading my own summary output correctly?)
    - see:
      ```py
      print('\n      '.join([f"<{x.tag}>: {len(x.getchildren())}" for x in ic_content.getchildren()[2].getchildren()[2].getchildren()]))
      ```
      etc.

- not sure how to deal with the content [`Contenu`] in Go parsers like [I've made before](https://github.com/lmmx/grc-issues/tree/master/src/processGRCissues) for bioinformatics formats (in which there's a set specification for which to write typed `struct`s against), but seems like the metadata [`Metadonnees`] will be standard/reliable enough to process...
  - that'll be all I'd need to get an idea of which parliamentary speeches are available in the XML