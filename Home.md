# Does today's web or EPUB meet the requirements for web publications?




 |  Req. #  |  Requirement  |  Web  |  EPUB  | 
 |  ---  |  ---  |  ---  |  ---  | 
 | Req. 1 | Web Publications should be able to make use of all features offered by the Open Web Platform (OWP). | yes | no | 
 | Req. 2 | A Web Publication should conform to the requirements of all horizontal dependencies: accessibility, internationalization, device independence, security, and privacy. | possible | possible (privacy/security becomes responsibility of reading system?) | 
 | Req. 3 | User agents may provide a method for escalating trust for a specific publication. | yes | no 
 | Req. 4 | A Web Publication, as a collection of resources, must be identified by either a single URL or a unique handle that can resolve to a single URL. | yes | no | 
 | Req. 5 | All constituent resources, and their contents, should be identified by either a URL or a unique handle that can resolve to a URL. | yes | no (there is a relative path to all resources) | 
 | Req. 6 | Web Publications should include technical metadata and descriptive metadata, including accessibility metadata, as well as any additional characteristics of the constituent resources. | yes | yes | 
 | Req. 7 | The information regarding the constituent resources of a Web Publication must be easily discovered and there should be a way to differentiate between essential and non-essential resources. | yes (lots of web techniques for performance) | no | 
 | Req. 8 | There should be a means to indicate the author’s preferred navigation structure among the resources of a Web Publication, and User Agents should provide an accessible way of navigating the same. | providing navigation is a responsibility of the content | yes | 
 | Req. 9 | A user agent should be able to reveal the navigable structure of a Web Publication as a table of contents that is accessible to users, including those with disabilities. | providing navigation is a responsibility of the content | yes | 
 | Req. 10 | For content that requires a player interface for time-based media, the Web Publication should provide the User Agent a way to navigate to a specific position in the content. | yes (TOCs, scrubbers, links with fragment ids, etc) | yes | 
 | Req. 11 | Authors of a Web Publication should be able to provide the user agent with information to access random parts of the publication. | yes, the content can provide any navigational structure it wants | you can have unlimited `nav` structures in EPUB, but the UA will not display them all outside of the HTML | 
 | Req. 12 | If there is a physical book version of the Web Publication, the user must have the ability to quickly browse to a corresponding pointer as identified in the physical book. | content can provide | yes | 
 | Req. 13 | A Web Publication should encompass publications such as audiobooks, graphic books, mixed media, and interactive media. | yes | no | 
 | Req. 14 | A Web Publication needs to support synchronization between text and time-based media. | are there polyfills? | yes | 
 | Req. 15 | Web Publications should be able to include data as resources, just as it does with text, images, etc. | yes | yes | 
 | Req. 16 | A Web Publication should be able to express the access control and write protections of the publication. | no | no | 
 | Req. 17 | It should be possible to create and distribute a Web Publication as a single unit over different protocols or physical media. | no | yes | 
 | Req. 18 | A Packaged Web Publication (PWP) should include means to map the identification of a constituent resource between the Web and its equivalent in a package. | ? | no (weird question) | 
 | Req. 19 | The publisher should be able to provide information in a Packaged Web Publication that can be used to check the origin of the publication and its authenticity. | yes | ? | 
 | Req. 20 | The publisher should be able to provide information in a Packaged Web Publication proving that the publication has not been tampered with during delivery. | yes | ? | 
 | Req. 21 | If a Web Publication contains time-based media, a user agent should provide a player interface that is accessible. | yes | yes | 
 | Req. 22 | In time-based media in a Web Publication, It should be possible to navigate not only by chapter/section but by short segments of time. | yes | yes (does fast-forward or scrubbing count?) | 
 | Req. 23 | If a Web Publication contains time-based media, a user should be able to understand the duration of the media, both in its entirety and of its constituent parts. | possible | yes, but does any EPUB reading system expose this information? | 
 | Req. 24 | User agents should provide the option for the user to save their progression in the publication and return the user to the last location they saved the next time they open the publication. | possible | yes | 
 | Req. 25 | The user must be able to leave the Web Publication and return to it at the last position they left from. The User Agent must retain the reading position, based on the last known position of the reader in the web publication. The position should be based on the reader's position in the file, within the reading order. | possible | yes 
 | Req. 26 | It should be possible to see the Web Publication in a “paginated” view. When a user agent renders a Web Publication in a paginated layout, it must lay out each document in the default reading order sequentially, with the last page of a resource being followed by the first page of the subsequent one. | the same hacks used in EPUB could conceivably be used in the web | yes | 
 | Req. 27 | A Web Publication should also be available offline. | possible with service workers etc. | yes | 
 | Req. 28 | A user agent needs to know the information required to allow the user to access content offline or actively streaming, based on the size and nature of the content, and conditions imposed by the user. | yes | maybe? do many EPUB reading systems support streaming video; allow user choice? | 
 | Req. 29 | The user must have the possibility to personalize his or her reading experience. This may include, for example, controlling such features as font size, choice of fonts, background and foreground color, tone of audio, etc. | yes (browser, operating system) and more customization can be created with CSS/JS.  | yes (reading system) | 
 | Req. 30 | A non-WP user agent should be able to access the content of a Web Publication. | yes | no | 
 | Req. 31 | The distribution of a Packaged Web Publication should not affect its iterations. | it's complicated | yes (you can distribute lots of copies of an EPUB, but perhaps can't trust that someone who modifies an EPUB actually changes the release identifier) | 
 | Req. 32 | The distribution of Packaged Web Publications should respect the existing processes and expectations of professional publishing channels as well as ad-hoc methods of distribution (eg. email). | no | yes | 
 | Req. 33 | There should be a way to indicate whether one or more Packaged Web Publication components contain (embedded) descriptive metadata. | there's no standard way | no | 
| Req. 34 | There should be a way to discover that one or more new components have been added to or deleted from a Web Publication. | it's complicated | no |
