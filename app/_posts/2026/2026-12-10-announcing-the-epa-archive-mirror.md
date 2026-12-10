---
title: Announcing the EPA Archive Mirror
date: 2026-12-10T12:00:00-08:00
author:
  - christopher-setzer
project: public-data-project
tags:
  - Public Data
  - Web Archiving
thumbnail: https://lil-blog-media.s3.amazonaws.com/nata-1999-benzene-map.png
---

<figure class="items-center text-center">
  <img class="aspect-3/2 object-cover" src="https://lil-blog-media.s3.amazonaws.com/nata-1999-benzene-map.png" alt="Map of county-level ambient benzene concentrations (detail)" />
  <figcaption>Map of county-level ambient benzene concentrations (detail) from the EPA's 1999 National Air Toxics Assessment. Source: <a href="https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fairtoxics%2Fnata1999%2Fweb%2Fpdf%2Fnata_pres_for_web_1205.pdf&ts=20261106061128&wacz=archive.epa.gov-008.wacz">EPA Archive Mirror</a>.</figcaption>
</figure>

This past October, _Mother Jones_ reported that the U.S. Environmental Protection Agency (EPA) intends to [shut down its online archive](https://www.motherjones.com/environment/2026/10/epa-online-archive-deletion-zeldin-camp-lejeune-trump-clean-power/) at the end of 2026. The [archive](https://archive.epa.gov/), which documents the EPA's web presence from the 1990s to the 2010s, includes many resources not found elsewhere. The EPA previously announced plans to retire the service in 2022, but scuttled them following [community objection](https://www.historians.org/perspectives-article/climate-preservation-sunset-of-epa-digital-archive-threatens-public-access-to-information-september-2022/).

On October 26, the [Public Data Project](https://lil.law.harvard.edu/our-work/public-data-project/) began capturing a present-day snapshot of the EPA Web Archive for long-term preservation. We're happy to announce that this collection, comprising hundreds of thousands of web pages, PDFs, images, datasets, and more, is now available to search, browse, and download via our [EPA Archive Mirror](https://lil.law.harvard.edu/epa-archive-mirror/).

<figure class="items-center text-center">
  <img class="aspect-3/2 object-top object-cover" src="https://lil-blog-media.s3.amazonaws.com/aquifer-contaminant-plume.png" alt="Map of aquifer contamination (detail)" />
  <figcaption>Map of aquifer contamination (detail) from a 2001 report on methods for profiling groundwater contaminant plume stability. Source: <a href="https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fepawaste%2Fhazard%2Fweb%2Fpdf%2Fr4_velsi.pdf&ts=20261029124436&wacz=archive.epa.gov-002.wacz">EPA Archive Mirror</a>.</figcaption>
</figure>

The resources in this collection will reward the interest of environmental researchers, historians, and citizens. Noteworthy landmarks include materials on the regulation of [pesticides](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fpesticides%2Fchemicalsearch%2Fchemical%2Ffoia%2Fweb%2Fhtml%2Findex.html&ts=20261029201942&wacz=archive.epa.gov-002.wacz) and [hazardous waste](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fepawaste%2Fhazard%2Fweb%2Fhtml%2Findex.html&ts=20261029131440&wacz=archive.epa.gov-002.wacz), a comprehensive archive of [EPA Newsroom](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Fwww.epa.gov%2Farchive%2Fepapages%2Fnewsroom_archive%2Fnewsreleases%2Findex.html&ts=20261028161357&wacz=www.epa.gov-001.wacz) releases, records from disasters such as the [Deepwater Horizon oil spill](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Femergency%2Fbpspill%2Fweb%2Fhtml%2Findex.html&ts=20261106092716&wacz=archive.epa.gov-008.wacz) and the [Dan River coal ash spill](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fepa%2Fdukeenergy-coalash.html&ts=20261028223322&wacz=archive.epa.gov-001.wacz), and National Air Toxics Assessments for [1996](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fairtoxics%2Fnata%2Fweb%2Fhtml%2Fnatsa.html&ts=20261028220837&wacz=archive.epa.gov-001.wacz), [1999](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fairtoxics%2Fnata1999%2Fweb%2Fhtml%2Findex.html&ts=20261028220517&wacz=archive.epa.gov-001.wacz), and [2002](https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fnata2002%2Fweb%2Fhtml%2Findex.html&ts=20261028085518&wacz=archive.epa.gov-001.wacz).

Users can find and view items in the collection using the mirror’s [full-text search interface](https://lil.law.harvard.edu/epa-archive-mirror/). Like our [Data.gov Archive Search](https://lil.law.harvard.edu/data-gov-archive/), this lightweight application runs entirely in the browser using web workers and HTTP range requests. (Read more about this approach in our [post on rethinking discovery](https://lil.law.harvard.edu/blog/2025/10/24/rethinking-data-discovery-for-libraries-and-digital-humanities/).) The captured web archive data, organized as a series of signed [BagIt packages](https://doi.org/10.17487/RFC8493), resides on cloud object storage furnished by our partners at [Source Cooperative](https://source.coop/harvard-lil/epa-archive/).

<figure class="items-center text-center">
  <img class="aspect-3/2 object-top object-cover" src="https://lil-blog-media.s3.amazonaws.com/lrt-mercury-mixing-map.png" alt="Map of atmospheric mercury mixing in 2004 (detail)" />
  <figcaption>Map of atmospheric mercury mixing in 2004 (detail) from a joint study by the EPA and Environment Canada. Source: <a href="https://lil.law.harvard.edu/epa-archive-mirror/?url=https%3A%2F%2Farchive.epa.gov%2Fbns%2Fweb%2Fpdf%2Fglbtsintegrationwkshpvenkatesh.pdf&ts=20261028061414&wacz=archive.epa.gov-001.wacz">EPA Archive Mirror</a>.</figcaption>
</figure>

Our work complements ongoing efforts by organizations such as the [Environmental Data and Governance Initiative](https://envirodatagov.org/), the [Data Rescue Project](https://www.datarescueproject.org/), and the [Internet Archive](https://web.archive.org/) to sustain the availability of EPA materials and environmental data more broadly. In the spirit of the familiar library principle that [lots of copies keep stuff safe](https://www.lockss.org/), we believe that many hands make a resilient public data ecosystem.

The Public Data Project welcomes your questions and other feedback on the EPA Archive Mirror. Feel free to view [our code on GitHub](https://github.com/harvard-lil/epa-archive-mirror/), explore the [archive data on Source Cooperative](https://source.coop/harvard-lil/epa-archive), or contact us at [publicdata@lil.law.harvard.edu](mailto:publicdata@lil.law.harvard.edu).
